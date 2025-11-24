$$\texttt{\`\`\`python}$$
# -*- coding: utf-8 -*-
"""
RR.py
Simulador Round Robin — Versión A (completa, editable, visual)
- Editor: Proceso | Llegada | Ejecución
- Botón Simular en el editor
- Quantum editable
- Gantt con columnas 0..30 (MAX_TIME = 30)
- Play / Pause / Step / Restart
- Tabla de resultados (Llegada, CPU, Espera, T-pos, Final, T-vt)
"""
import collections
import tkinter as tk
from tkinter import ttk, messagebox

# ----------------------------
# Config / Datos por defecto
# ----------------------------
DEFAULT_PROCESS_DATA = [
    {'id': 1, 'proceso': 'A', 'arrival': 1, 'burst': 6},
    {'id': 2, 'proceso': 'B', 'arrival': 5, 'burst': 3},
    {'id': 3, 'proceso': 'C', 'arrival': 0, 'burst': 3},

]
DEFAULT_QUANTUM = 3
MAX_TIME = 30

COLOR_BG = "#f7f7f7"
COLOR_EXEC = "#4f46e5"
COLOR_READY = "#facc15"
COLOR_IDLE = "#e5e7eb"

# ----------------------------
# Modelo
# ----------------------------
class Proceso:
    def __init__(self, alias, arrival, burst):
        self.alias = alias
        self.arrival = int(arrival)
        self.burst = int(burst)
        self.remaining = int(burst)
        self.finish = -1
        self.wait = 0.0
        self.tsys_vt = 0.0
        self.tsys_pos = 0.0

    def finalize(self):
        if self.finish == -1:
            return
        self.tsys_vt = self.finish - self.arrival
        self.wait = self.tsys_vt - self.burst
        self.tsys_pos = self.wait + self.burst

# ----------------------------
# Algoritmo Round Robin
# ----------------------------
def round_robin(data, quantum):
    """
    Ejecuta RR desde t=0. Devuelve:
    - completados: lista de Proceso (con finish, wait, tsys calculados)
    - historial_ejec: list of (alias_or_IDLE, start, end)
    - historial_cola: list of (time, executingAlias, [readyAliases])
    """
    procs = [Proceso(p['proceso'], p['arrival'], p['burst']) for p in data]
    pendientes = sorted(procs, key=lambda x: x.arrival)
    cola = collections.deque()
    t = 0
    historial_ejec = []
    historial_cola = []
    completados = []

    def registrar(time, ejecutando=None):
        exec_alias = ejecutando.alias if ejecutando else None
        ready = [x.alias for x in cola]
        if not historial_cola or historial_cola[-1] != (time, exec_alias, ready):
            historial_cola.append((time, exec_alias, ready))

    # cargar arrivals en t=0
    while pendientes and pendientes[0].arrival <= t:
        cola.append(pendientes.pop(0))
    registrar(t)

    while len(completados) < len(procs):
        if not cola:
            if pendientes:
                next_arr = pendientes[0].arrival
                if next_arr > t:
                    historial_ejec.append(("--IDLE--", t, next_arr))
                t = next_arr
                while pendientes and pendientes[0].arrival <= t:
                    cola.append(pendientes.pop(0))
                registrar(t)
                continue
            else:
                break

        cur = cola.popleft()
        tq = min(cur.remaining, quantum)
        start = t
        registrar(start, cur)

        t += tq
        cur.remaining -= tq
        historial_ejec.append((cur.alias, start, t))

        # procesos que llegan DURANTE la ráfaga: agregarlos y registrar su llegada
        while pendientes and pendientes[0].arrival <= t:
            nuevo = pendientes.pop(0)
            cola.append(nuevo)
            registrar(nuevo.arrival, cur)

        if cur.remaining == 0:
            cur.finish = t
            cur.finalize()
            completados.append(cur)
        else:
            cola.append(cur)

        registrar(t, None)

    completados.sort(key=lambda x: x.alias)
    return completados, historial_ejec, historial_cola

# ----------------------------
# Interfaz (App)
# ----------------------------
class App:
    def __init__(self, root):
        self.root = root
        root.title("Round Robin — Simulador (Gantt 0..30)")
        root.geometry("1200x780")
        root.configure(bg=COLOR_BG)

        # datos (editable)
        self.data = [{"id": p["id"], "proceso": p["proceso"], "arrival": p["arrival"], "burst": p["burst"]} for p in DEFAULT_PROCESS_DATA]

        # Eliminamos uso confuso de IntVar y creamos Entry explícito para Quantum
        self.ent_quantum = None

        # resultados / estados
        self.results = []
        self.hist_ejec = []
        self.hist_cola = []
        self.exec_map = {}
        self.per_time = []

        # playback
        self.t = 0
        self.playing = False
        self.after_id = None

        # Layout
        top = tk.Frame(root, bg=COLOR_BG)
        top.pack(fill="x", padx=8, pady=6)
        self.lbl_time = tk.Label(top, text="t = 0", font=("Arial",12,"bold"), bg=COLOR_BG)
        self.lbl_cpu  = tk.Label(top, text="CPU: -", bg=COLOR_BG)
        self.lbl_q   = tk.Label(top, text="Cola: []", bg=COLOR_BG)
        self.lbl_time.pack(side="left", padx=8); self.lbl_cpu.pack(side="left", padx=12); self.lbl_q.pack(side="left", padx=12)

        main = tk.Frame(root, bg=COLOR_BG); main.pack(fill="both", expand=True, padx=8, pady=4)

        # ------------------ LEFT: editor ------------------
        left = tk.Frame(main, bg=COLOR_BG); left.pack(side="left", fill="y", padx=(0,8))

        frm = tk.LabelFrame(left, text="Editor de Procesos", bg=COLOR_BG)
        frm.pack(fill="x", padx=4, pady=6)

        tk.Label(frm, text="Proceso:", bg=COLOR_BG).grid(row=0, column=0, padx=4, pady=4)
        tk.Label(frm, text="Llegada:", bg=COLOR_BG).grid(row=0, column=2, padx=4, pady=4)
        tk.Label(frm, text="Ejecución:", bg=COLOR_BG).grid(row=0, column=4, padx=4, pady=4)

        self.ent_proc = tk.Entry(frm, width=6); self.ent_arr = tk.Entry(frm, width=8); self.ent_burst = tk.Entry(frm, width=8)
        self.ent_proc.grid(row=0, column=1, padx=4); self.ent_arr.grid(row=0, column=3, padx=4); self.ent_burst.grid(row=0, column=5, padx=4)

        # Botones editor (Agregar / Actualizar / Eliminar / Simular)
        btn_row = tk.Frame(frm, bg=COLOR_BG); btn_row.grid(row=1, column=0, columnspan=6, pady=(6,2))
        tk.Button(btn_row, text="Agregar proceso", command=self.add_process).grid(row=0, column=0, padx=4)
        tk.Button(btn_row, text="Actualizar proceso", command=self.update_process).grid(row=0, column=1, padx=4)
        tk.Button(btn_row, text="Eliminar proceso", command=self.delete_process).grid(row=0, column=2, padx=4)
        tk.Button(btn_row, text="Simular", command=self.on_simulate).grid(row=0, column=3, padx=12)

        # ---------------------------
        # Quantum editable (fix)
        # ---------------------------
        frm_q = tk.Frame(left, bg=COLOR_BG)
        frm_q.pack(fill="x", padx=4, pady=(6,4))

        tk.Label(frm_q, text="Quantum:", bg=COLOR_BG).pack(side="left", padx=4)
        self.ent_quantum = tk.Entry(frm_q, width=6)
        self.ent_quantum.pack(side="left")
        self.ent_quantum.delete(0, tk.END)
        self.ent_quantum.insert(0, str(DEFAULT_QUANTUM))

        # Treeview de procesos (editable via selection + form)
        tk.Label(left, text="Lista de Procesos", bg=COLOR_BG, font=("Arial",10,"bold")).pack(pady=(6,0))
        self.proc_tbl = ttk.Treeview(left, columns=("proceso","arrival","burst"), show="headings", height=12)
        self.proc_tbl.heading("proceso", text="Proceso")
        self.proc_tbl.heading("arrival", text="Llegada")
        self.proc_tbl.heading("burst", text="Ejecución")
        self.proc_tbl.column("proceso", width=70, anchor="center")
        self.proc_tbl.column("arrival", width=70, anchor="center")
        self.proc_tbl.column("burst", width=70, anchor="center")
        self.proc_tbl.pack()
        self.proc_tbl.bind("<<TreeviewSelect>>", self.load_selected_process)

        # poblar left list
        self.refresh_proc_tbl_initial()

        # ------------------ RIGHT: Gantt + controls + results ------------------
        right = tk.Frame(main, bg=COLOR_BG); right.pack(side="left", fill="both", expand=True)

        # Gantt Treeview columns P | 0..MAX_TIME
        cols = ["P"] + [str(i) for i in range(0, MAX_TIME+1)]
        self.gantt = ttk.Treeview(right, columns=cols, show="headings", height=12)
        for c in cols:
            self.gantt.heading(c, text=c)
            self.gantt.column(c, width=28, anchor="center")
        self.gantt.pack(fill="x", padx=4, pady=(0,6))

        # insertar filas para cada proceso y fila IDLE
        self.ensure_gantt_rows()

        # Controls: Play / Pause / Step / Restart
        ctl = tk.Frame(right, bg=COLOR_BG); ctl.pack(fill="x", pady=6)
        tk.Button(ctl, text="▶ Play", command=self.play).grid(row=0, column=0, padx=6)
        tk.Button(ctl, text="⏸ Pausa", command=self.pause).grid(row=0, column=1, padx=6)
        tk.Button(ctl, text="⏭ Paso", command=self.step).grid(row=0, column=2, padx=6)
        tk.Button(ctl, text="🔁 Reiniciar", command=self.restart).grid(row=0, column=3, padx=6)

        # Estado por proceso (llegada / burst / estado)
        st_frame = tk.Frame(right, bg=COLOR_BG); st_frame.pack(side="left", fill="y", padx=(0,8))
        tk.Label(st_frame, text="Estado (tiempo real)", bg=COLOR_BG, font=("Arial",10,"bold")).pack(pady=(0,6))
        self.state_tbl = ttk.Treeview(st_frame, columns=("arrival","burst","status"), show="headings", height=12)
        self.state_tbl.heading("arrival", text="Lleg")
        self.state_tbl.heading("burst", text="Burst")
        self.state_tbl.heading("status", text="Estado")
        self.state_tbl.column("arrival", width=60, anchor="center")
        self.state_tbl.column("burst", width=60, anchor="center")
        self.state_tbl.column("status", width=140, anchor="center")
        self.state_tbl.pack()
        self.init_state_tbl()

        # Resultados por proceso (tabla)
        res_frame = tk.Frame(right, bg=COLOR_BG); res_frame.pack(side="left", fill="both", expand=True)
        tk.Label(res_frame, text="Resultados por proceso", bg=COLOR_BG, font=("Arial",10,"bold")).pack(anchor="w")
        cols2 = ("Llegada","CPU","Espera","T-pos","Final","T-vt")
        self.results_tbl = ttk.Treeview(res_frame, columns=cols2, show="headings", height=8)
        for c in cols2:
            self.results_tbl.heading(c, text=c); self.results_tbl.column(c, width=100, anchor="center")
        self.results_tbl.pack(fill="both", expand=True, padx=4, pady=(4,0))

    # ----------------------------
    # helpers: proc table
    # ----------------------------
    def refresh_proc_tbl_initial(self):
        """Pobla la tabla de procesos inicial sin modificar gantt (usado al iniciar)."""
        for iid in self.proc_tbl.get_children(): self.proc_tbl.delete(iid)
        for p in self.data:
            self.proc_tbl.insert("", "end", iid=p["proceso"], values=(p["proceso"], p["arrival"], p["burst"]))

    def refresh_proc_tbl(self):
        """Actualiza la tabla de procesos desde self.data y sincroniza Gantt rows."""
        for iid in self.proc_tbl.get_children(): self.proc_tbl.delete(iid)
        for p in self.data:
            self.proc_tbl.insert("", "end", iid=p["proceso"], values=(p["proceso"], p["arrival"], p["burst"]))
        # rebuild gantt rows to match data
        self.rename_gantt_rows()
        self.init_state_tbl()

    def load_selected_process(self, event):
        sel = self.proc_tbl.selection()
        if not sel: return
        iid = sel[0]
        vals = self.proc_tbl.item(iid, "values")
        # values: (proceso, arrival, burst)
        self.ent_proc.delete(0, tk.END); self.ent_arr.delete(0, tk.END); self.ent_burst.delete(0, tk.END)
        self.ent_proc.insert(0, vals[0]); self.ent_arr.insert(0, vals[1]); self.ent_burst.insert(0, vals[2])

    def add_process(self):
        proc = self.ent_proc.get().strip()
        arr = self.ent_arr.get().strip()
        bur = self.ent_burst.get().strip()
        if not (proc and arr.isdigit() and bur.isdigit()):
            messagebox.showerror("Error", "Ingrese Proceso (letra), Llegada (>=0) y Ejecución (>0).")
            return
        if any(p["proceso"] == proc for p in self.data):
            messagebox.showerror("Error", "Ya existe un proceso con ese nombre.")
            return
        new_id = max([p["id"] for p in self.data]) + 1 if self.data else 1
        self.data.append({"id": new_id, "proceso": proc, "arrival": int(arr), "burst": int(bur)})
        self.refresh_proc_tbl()

    def update_process(self):
        sel = self.proc_tbl.selection()
        if not sel:
            messagebox.showwarning("Atención", "Seleccione un proceso para actualizar.")
            return
        proc = self.ent_proc.get().strip(); arr = self.ent_arr.get().strip(); bur = self.ent_burst.get().strip()
        if not (proc and arr.isdigit() and bur.isdigit()):
            messagebox.showerror("Error", "Ingrese Proceso, Llegada (>=0) y Ejecución (>0).")
            return
        iid = sel[0]
        # update in self.data by old iid
        updated = False
        for p in self.data:
            if p["proceso"] == iid:
                p["proceso"] = proc
                p["arrival"] = int(arr)
                p["burst"] = int(bur)
                updated = True
                break
        if not updated:
            messagebox.showerror("Error", "No se encontró el proceso para actualizar.")
            return
        self.refresh_proc_tbl()

    def delete_process(self):
        sel = self.proc_tbl.selection()
        if not sel:
            messagebox.showwarning("Atención", "Seleccione un proceso para eliminar.")
            return
        iid = sel[0]
        self.data = [p for p in self.data if p["proceso"] != iid]
        self.refresh_proc_tbl()

    # ensure gantt rows exist
    def ensure_gantt_rows(self):
        existing = set(self.gantt.get_children())
        for p in self.data:
            if p["proceso"] not in existing:
                vals = [p["proceso"]] + [""]*(MAX_TIME+1)
                self.gantt.insert("", "end", iid=p["proceso"], values=vals)
        if "--IDLE--" not in existing:
            self.gantt.insert("", "end", iid="--IDLE--", values=["--IDLE--"] + [""]*(MAX_TIME+1))

    def rename_gantt_rows(self):
        # recreate gantt rows to match self.data order
        cols = self.gantt["columns"]
        # preserve existing contents optionally (we clear to keep code simple)
        for iid in self.gantt.get_children():
            self.gantt.delete(iid)
        for p in self.data:
            vals = [p["proceso"]] + [""]*(MAX_TIME+1)
            self.gantt.insert("", "end", iid=p["proceso"], values=vals)
        # ensure IDLE row
        self.gantt.insert("", "end", iid="--IDLE--", values=["--IDLE--"] + [""]*(MAX_TIME+1))

    # ----------------------------
    # simulation / repaint
    # ----------------------------
    def on_simulate(self):
        # validate table data and load into self.data
        new = []
        for iid in self.proc_tbl.get_children():
            vals = self.proc_tbl.item(iid, "values")
            try:
                arr = int(vals[1]); burst = int(vals[2])
                if arr < 0 or burst <= 0:
                    raise ValueError
            except Exception:
                messagebox.showerror("Error", "Revisa: arrival>=0 y ejecucion>0")
                return
            new.append({"id": 0, "proceso": vals[0], "arrival": arr, "burst": burst})
        self.data = new
        # clear gantt
        self.clear_gantt()
        # recompute
        self.recompute_simulation()
        # paint initial empty Gantt and results
        self.populate_results_table()
        self.init_state_tbl()
        self.t = 0
        self.pause()

    def recompute_simulation(self):
        # read quantum from entry (validated)
        q = DEFAULT_QUANTUM
        try:
            if self.ent_quantum:
                q_try = int(self.ent_quantum.get())
                if q_try > 0:
                    q = q_try
                else:
                    raise ValueError("Quantum debe ser entero positivo")
        except Exception:
            messagebox.showwarning("Quantum inválido", f"Quantum inválido, se usará {DEFAULT_QUANTUM}")
            q = DEFAULT_QUANTUM

        self.results, self.hist_ejec, self.hist_cola = round_robin(self.data, q)
        # exec_map: time -> alias (if executing)
        self.exec_map = {}
        for alias, s, e in self.hist_ejec:
            if alias == "--IDLE--": continue
            for tt in range(s, e):
                self.exec_map[tt] = alias
        # per_time states
        self.per_time = []
        for t in range(0, MAX_TIME+1):
            st = next((h for h in reversed(self.hist_cola) if h[0] <= t), None)
            ready = st[2] if st else []
            exec_alias = self.exec_map.get(t, None)
            # arrivals inference (not precise list of new arrivals but ok for display)
            arrivals = []
            for entry in self.hist_cola:
                if entry[0] == t:
                    arrivals = entry[2]
            self.per_time.append({"time": t, "executing": exec_alias, "ready": ready, "arrivals": arrivals})

    # populate results table
    def populate_results_table(self):
        for iid in self.results_tbl.get_children(): self.results_tbl.delete(iid)
        for p in self.results:
            self.results_tbl.insert("", "end", iid=p.alias,
                                    values=(p.arrival, p.burst, f"{p.wait:.2f}", f"{p.tsys_pos:.2f}", p.finish, f"{p.tsys_vt:.2f}"))

    # state table (arrival, burst, status)
    def init_state_tbl(self):
        for iid in self.state_tbl.get_children(): self.state_tbl.delete(iid)
        for p in self.data:
            status = "No llegó" if p["arrival"] > 0 else "En cola"
            self.state_tbl.insert("", "end", iid=p["proceso"], values=(p["arrival"], p["burst"], status))

    # clear gantt content (but keep rows)
    def clear_gantt(self):
        for iid in self.gantt.get_children():
            for col in self.gantt["columns"]:
                if col == "P":
                    try:
                        self.gantt.set(iid, col, self.gantt.item(iid, "values")[0])
                    except Exception:
                        pass
                    continue
                try:
                    self.gantt.set(iid, col, "")
                except Exception:
                    pass

    # paint a time column t in gantt and update state labels
    def paint_time(self, t):
        if t < 0 or t > MAX_TIME:
            return
        info = self.per_time[t]
        exec_alias = info["executing"]
        ready = info["ready"]

        self.lbl_time.config(text=f"t = {t}")
        self.lbl_cpu.config(text=f"CPU: {exec_alias if exec_alias else '-'}")
        self.lbl_q.config(text=f"Cola: {ready}")

        # update state table statuses
        for p in self.data:
            alias = p["proceso"]
            if p["arrival"] > t:
                status = "No llegó"
            elif p["arrival"] == t:
                status = "Acaba de llegar"
            elif exec_alias == alias:
                status = "Ejecutando"
            elif alias in ready:
                status = "En cola"
            else:
                finished = any((r.finish != -1 and r.alias == alias) for r in self.results)
                status = "Finalizado" if finished and p["arrival"] <= t else "En espera"
            try:
                self.state_tbl.set(alias, "status", status)
            except Exception:
                pass

        # paint gantt column named str(t)
        colname = str(t)
        for p in self.data:
            a = p["proceso"]
            if p["arrival"] > t:
                # before arrival, keep blank
                continue
            if exec_alias == a:
                self.gantt.set(a, colname, "E")
            elif a in ready:
                self.gantt.set(a, colname, "P")
        if exec_alias is None:
            try:
                self.gantt.set("--IDLE--", colname, "-")
            except Exception:
                pass

    # playback controls
    def play(self):
        if self.playing:
            return
        # ensure simulation computed
        if not self.per_time:
            self.recompute_simulation()
            self.populate_results_table()
            self.init_state_tbl()
        self.playing = True
        self._advance()

    def _advance(self):
        if not self.playing:
            return
        if self.t > MAX_TIME:
            self.pause(); return
        self.paint_time(self.t)
        self.t += 1
        self.after_id = self.root.after(600, self._advance)

    def pause(self):
        if not self.playing:
            return
        self.playing = False
        if self.after_id:
            try:
                self.root.after_cancel(self.after_id)
            except Exception:
                pass
            self.after_id = None

    def step(self):
        self.pause()
        if not self.per_time:
            self.recompute_simulation()
            self.populate_results_table()
            self.init_state_tbl()
        if self.t <= MAX_TIME:
            self.paint_time(self.t)
            self.t += 1

    def restart(self):
        self.pause()
        self.t = 0
        self.clear_gantt()
        self.init_state_tbl()
        self.lbl_time.config(text="t = 0"); self.lbl_cpu.config(text="CPU: -"); self.lbl_q.config(text="Cola: []")

# ----------------------------
# Run
# ----------------------------
if __name__ == "__main__":
    root = tk.Tk()
    App(root)
    root.mainloop()

$$\texttt{\`\`\`}$$