```python

# -*- coding: utf-8 -*-
"""
RR.py - Versión Corregida y Optimizada (GUI)
- CORRECCIÓN LÓGICA: Tiempo de Respuesta (T-pos) calculado correctamente.
- CORRECCIÓN SINTÁCTICA: Manejo robusto de la selección de procesos.
- CORRECCIÓN UI: Ventana redimensionable y maximizable.
- CORRECCIÓN FINAL: Lógica de pintado del Gantt: Solo usa 'E' y 'P' (celda vacía para Finalizado).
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
MAX_TIME = 30 # Máximo tiempo de visualización para el Gantt

COLOR_BG = "#f7f7f7"
COLOR_EXEC = "#4f46e5"
COLOR_READY = "#facc15"
COLOR_IDLE = "#e5e7eb"
PLAYBACK_DELAY_MS = 600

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
        self.tsys_pos = 0.0 # T-pos (Tiempo de Respuesta)

    def finalize(self):
        """Calcula T-vt (Retorno) y Tiempo de Espera."""
        if self.finish == -1:
            return
        self.tsys_vt = self.finish - self.arrival
        self.wait = self.tsys_vt - self.burst
        # Tsys_pos (Tiempo de Respuesta) ya fue calculado al inicio de la primera ejecución.

    def set_first_response(self, first_exec_time):
        """Método para registrar el T-pos corregido."""
        self.tsys_pos = first_exec_time - self.arrival

# ----------------------------
# Algoritmo Round Robin (Corregido)
# ----------------------------
def round_robin(data, quantum):
    """
    Ejecuta RR desde t=0.
    """
    procs = [Proceso(p['proceso'], p['arrival'], p['burst']) for p in data]
    pendientes = sorted(procs, key=lambda x: x.arrival)
    cola = collections.deque()
    first_exec_time_map = {p.alias: -1 for p in procs} # Rastrea el tiempo de la primera ejecución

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

        # *** Registrar el tiempo de primera respuesta (T-pos) ***
        if first_exec_time_map[cur.alias] == -1:
            first_exec_time_map[cur.alias] = start
            cur.set_first_response(start)

        t += tq
        cur.remaining -= tq
        historial_ejec.append((cur.alias, start, t))

        # procesos que llegan DURANTE la ráfaga
        while pendientes and pendientes[0].arrival <= t:
            cola.append(pendientes.pop(0))
            # Registrar el estado en el punto exacto de la llegada
            registrar(t, cur)

        if cur.remaining == 0:
            cur.finish = t
            cur.finalize()
            completados.append(cur)
        else:
            cola.append(cur)

        registrar(t, None)

    # Asegurarse de que el último tiempo se registre si no fue una finalización
    if historial_cola and historial_cola[-1][0] < t:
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
        
        # Configuración de estilos para resaltar celdas
        style = ttk.Style()
        style.theme_use('clam')
        style.configure("Exec.Cell", background=COLOR_EXEC, foreground="white")
        style.configure("Ready.Cell", background=COLOR_READY, foreground="black")
        style.configure("Idle.Cell", background=COLOR_IDLE, foreground="gray")
        style.configure("P.Column", anchor="center")
        
        self.data = [{"id": p["id"], "proceso": p["proceso"], "arrival": p["arrival"], "burst": p["burst"]} for p in DEFAULT_PROCESS_DATA]
        self.ent_quantum = None
        self.results = []; self.hist_ejec = []; self.hist_cola = []; self.exec_map = []; self.per_time = []
        self.t = 0; self.playing = False; self.after_id = None

        # Layout
        top = tk.Frame(root, bg=COLOR_BG)
        top.pack(fill="x", padx=8, pady=6)
        self.lbl_time = tk.Label(top, text="t = 0", font=("Arial",12,"bold"), bg=COLOR_BG)
        self.lbl_cpu  = tk.Label(top, text="CPU: -", bg=COLOR_BG)
        self.lbl_q   = tk.Label(top, text="Cola: []", bg=COLOR_BG)
        self.lbl_time.pack(side="left", padx=8); self.lbl_cpu.pack(side="left", padx=12); self.lbl_q.pack(side="left", padx=12)

        main = tk.Frame(root, bg=COLOR_BG); main.pack(fill="both", expand=True, padx=8, pady=4)
        left = tk.Frame(main, bg=COLOR_BG); left.pack(side="left", fill="y", padx=(0,8))
        right = tk.Frame(main, bg=COLOR_BG); right.pack(side="left", fill="both", expand=True)
        
        self._setup_left_panel(left)
        self._setup_right_panel(right)
        
        self.refresh_proc_tbl_initial(); self.ensure_gantt_rows(); self.init_state_tbl()

    def _setup_left_panel(self, parent):
        # Editor de Procesos
        frm = tk.LabelFrame(parent, text="Editor de Procesos", bg=COLOR_BG); frm.pack(fill="x", padx=4, pady=6)
        tk.Label(frm, text="Proceso:", bg=COLOR_BG).grid(row=0, column=0, padx=4, pady=4)
        tk.Label(frm, text="Llegada:", bg=COLOR_BG).grid(row=0, column=2, padx=4, pady=4)
        tk.Label(frm, text="Ejecución:", bg=COLOR_BG).grid(row=0, column=4, padx=4, pady=4)
        self.ent_proc = tk.Entry(frm, width=6); self.ent_arr = tk.Entry(frm, width=8); self.ent_burst = tk.Entry(frm, width=8)
        self.ent_proc.grid(row=0, column=1, padx=4); self.ent_arr.grid(row=0, column=3, padx=4); self.ent_burst.grid(row=0, column=5, padx=4)
        btn_row = tk.Frame(frm, bg=COLOR_BG); btn_row.grid(row=1, column=0, columnspan=6, pady=(6,2))
        tk.Button(btn_row, text="➕ Agregar", command=self.add_process).grid(row=0, column=0, padx=4)
        tk.Button(btn_row, text="🔄 Actualizar", command=self.update_process).grid(row=0, column=1, padx=4)
        tk.Button(btn_row, text="🗑️ Eliminar", command=self.delete_process).grid(row=0, column=2, padx=4)
        tk.Button(btn_row, text="▶️ Simular", bg=COLOR_EXEC, fg="white", command=self.on_simulate).grid(row=0, column=3, padx=12)

        # Quantum
        frm_q = tk.Frame(parent, bg=COLOR_BG); frm_q.pack(fill="x", padx=4, pady=(6,4))
        tk.Label(frm_q, text="Quantum:", bg=COLOR_BG).pack(side="left", padx=4)
        self.ent_quantum = tk.Entry(frm_q, width=6); self.ent_quantum.delete(0, tk.END); self.ent_quantum.insert(0, str(DEFAULT_QUANTUM)); self.ent_quantum.pack(side="left")

        # Tabla de Procesos
        tk.Label(parent, text="Lista de Procesos", bg=COLOR_BG, font=("Arial",10,"bold")).pack(pady=(6,0))
        self.proc_tbl = ttk.Treeview(parent, columns=("proceso","arrival","burst"), show="headings", height=12)
        for col, text, w in [("proceso","Proceso",70), ("arrival","Llegada",70), ("burst","Ejecución",70)]:
            self.proc_tbl.heading(col, text=text); self.proc_tbl.column(col, width=w, anchor="center")
        self.proc_tbl.pack(); self.proc_tbl.bind("<<TreeviewSelect>>", self.load_selected_process)

    def _setup_right_panel(self, parent):
        # Gantt
        tk.Label(parent, text="Diagrama de Gantt", bg=COLOR_BG, font=("Arial",10,"bold")).pack(anchor="w", pady=(0,4))
        cols = ["P"] + [str(i) for i in range(0, MAX_TIME+1)]
        self.gantt = ttk.Treeview(parent, columns=cols, show="headings", height=12)
        for c in cols:
            self.gantt.heading(c, text=c)
            self.gantt.column(c, width=28, anchor="center")
        self.gantt.pack(fill="x", padx=4, pady=(0,6))
        
        # Asignar tags (Necesario para estilos dinámicos)
        # Nota: El tag '-' ha sido eliminado de la lógica de pintado
        self.gantt.tag_configure('E', background=COLOR_EXEC, foreground='white')
        self.gantt.tag_configure('P', background=COLOR_READY, foreground='black')
        self.gantt.tag_configure('-', background=COLOR_IDLE, foreground='gray') # Se mantiene por si se quiere volver a usar

        # Controles
        ctl = tk.Frame(parent, bg=COLOR_BG); ctl.pack(fill="x", pady=6)
        tk.Button(ctl, text="▶ Play", command=self.play).grid(row=0, column=0, padx=6)
        tk.Button(ctl, text="⏸ Pausa", command=self.pause).grid(row=0, column=1, padx=6)
        tk.Button(ctl, text="⏭ Paso", command=self.step).grid(row=0, column=2, padx=6)
        tk.Button(ctl, text="🔁 Reiniciar", command=self.restart).grid(row=0, column=3, padx=6)

        # Bottom Frame: Estado + Resultados
        bottom_frame = tk.Frame(parent, bg=COLOR_BG); bottom_frame.pack(fill="both", expand=True, pady=10)

        # Estado por proceso
        st_frame = tk.Frame(bottom_frame, bg=COLOR_BG); st_frame.pack(side="left", fill="y", padx=(0,8))
        tk.Label(st_frame, text="Estado (Tiempo Real)", bg=COLOR_BG, font=("Arial",10,"bold")).pack(pady=(0,6))
        self.state_tbl = ttk.Treeview(st_frame, columns=("arrival","burst","status"), show="headings", height=8)
        self.state_tbl.heading("arrival", text="Lleg"); self.state_tbl.heading("burst", text="Burst"); self.state_tbl.heading("status", text="Estado")
        self.state_tbl.column("arrival", width=60, anchor="center"); self.state_tbl.column("burst", width=60, anchor="center"); self.state_tbl.column("status", width=140, anchor="center")
        self.state_tbl.pack()
        self.state_tbl.tag_configure("exec_highlight", background=COLOR_EXEC, foreground="white")

        # Resultados
        res_frame = tk.Frame(bottom_frame, bg=COLOR_BG); res_frame.pack(side="left", fill="both", expand=True)
        tk.Label(res_frame, text="Resultados por Proceso (Tiempos en t)", bg=COLOR_BG, font=("Arial",10,"bold")).pack(anchor="w")
        cols2 = ("Llegada","CPU","Espera","T-pos","Final","T-vt")
        self.results_tbl = ttk.Treeview(res_frame, columns=cols2, show="headings", height=8)
        for c in cols2:
            self.results_tbl.heading(c, text=c); self.results_tbl.column(c, width=100, anchor="center")
        self.results_tbl.pack(fill="both", expand=True, padx=4, pady=(4,0))
        
        # Promedios
        self._setup_averages_panel(res_frame)

    def _setup_averages_panel(self, parent):
        avg_frame = tk.Frame(parent, bg=COLOR_BG); avg_frame.pack(fill="x", pady=6)
        tk.Label(avg_frame, text="Tiempos Promedio:", bg=COLOR_BG, font=("Arial",10,"bold")).pack(side="left", padx=4)
        self.lbl_avg_wait = tk.Label(avg_frame, text="Espera: -", bg=COLOR_EXEC, fg="white", font=("Arial",10,"bold"), padx=5, pady=2); self.lbl_avg_wait.pack(side="left", padx=8)
        self.lbl_avg_tsys_vt = tk.Label(avg_frame, text="Retorno (T-vt): -", bg=COLOR_EXEC, fg="white", font=("Arial",10,"bold"), padx=5, pady=2); self.lbl_avg_tsys_vt.pack(side="left", padx=8)
        self.lbl_avg_tsys_pos = tk.Label(avg_frame, text="Respuesta (T-pos): -", bg=COLOR_EXEC, fg="white", font=("Arial",10,"bold"), padx=5, pady=2); self.lbl_avg_tsys_pos.pack(side="left", padx=8)

    # --- Funciones de Utilidad (Editores/Tablas) ---
    def refresh_proc_tbl_initial(self):
        for iid in self.proc_tbl.get_children(): self.proc_tbl.delete(iid)
        for p in self.data:
            self.proc_tbl.insert("", "end", iid=p["proceso"], values=(p["proceso"], p["arrival"], p["burst"]))

    def refresh_proc_tbl(self):
        for iid in self.proc_tbl.get_children(): self.proc_tbl.delete(iid)
        for p in self.data:
            self.proc_tbl.insert("", "end", iid=p["proceso"], values=(p["proceso"], p["arrival"], p["burst"]))
        self.rename_gantt_rows()
        self.init_state_tbl()

    def load_selected_process(self, event):
        sel = self.proc_tbl.selection()
        if not sel: 
            return 
            
        vals = self.proc_tbl.item(sel[0], "values")
        self.ent_proc.delete(0, tk.END); self.ent_arr.delete(0, tk.END); self.ent_burst.delete(0, tk.END)
        self.ent_proc.insert(0, vals[0]); self.ent_arr.insert(0, vals[1]); self.ent_burst.insert(0, vals[2])

    def add_process(self):
        proc = self.ent_proc.get().strip().upper(); arr = self.ent_arr.get().strip(); bur = self.ent_burst.get().strip()
        if not (proc.isalpha() and len(proc) == 1 and arr.isdigit() and bur.isdigit() and int(bur) > 0 and int(arr) >= 0):
            messagebox.showerror("Error", "Entrada inválida."); return
        if any(p["proceso"] == proc for p in self.data): messagebox.showerror("Error", "Proceso ya existe."); return
        new_id = max([p["id"] for p in self.data]) + 1 if self.data else 1
        self.data.append({"id": new_id, "proceso": proc, "arrival": int(arr), "burst": int(bur)}); self.refresh_proc_tbl()

    def update_process(self):
        sel = self.proc_tbl.selection()
        if not sel: 
            messagebox.showwarning("Atención", "Seleccione un proceso.")
            return
            
        proc = self.ent_proc.get().strip().upper(); arr = self.ent_arr.get().strip(); bur = self.ent_burst.get().strip()
        if not (proc.isalpha() and len(proc) == 1 and arr.isdigit() and bur.isdigit() and int(bur) > 0 and int(arr) >= 0):
            messagebox.showerror("Error", "Entrada inválida."); return
        for p in self.data:
            if p["proceso"] == sel[0]: p["proceso"] = proc; p["arrival"] = int(arr); p["burst"] = int(bur); break
        self.refresh_proc_tbl(); self.proc_tbl.selection_set(proc)

    def delete_process(self):
        sel = self.proc_tbl.selection()
        if not sel: 
            messagebox.showwarning("Atención", "Seleccione un proceso.")
            return
            
        self.data = [p for p in self.data if p["proceso"] != sel[0]]; self.refresh_proc_tbl()

    def ensure_gantt_rows(self):
        for iid in self.gantt.get_children(): self.gantt.delete(iid)
        self.rename_gantt_rows()

    def rename_gantt_rows(self):
        for iid in self.gantt.get_children(): self.gantt.delete(iid)
        for p in self.data: 
            vals = [p["proceso"]] + [""]*(MAX_TIME+1)
            self.gantt.insert("", "end", iid=p["proceso"], values=vals)
        # La fila IDLE se mantiene para mostrar 'P' cuando el CPU está inactivo
        self.gantt.insert("", "end", iid="--IDLE--", values=["--IDLE--"] + [""]*(MAX_TIME+1)) 

    def init_state_tbl(self):
        for iid in self.state_tbl.get_children(): self.state_tbl.delete(iid)
        for p in self.data:
            status = f"Llega en t={p['arrival']}" if p["arrival"] > 0 else "En cola (Llegó en t=0)"
            self.state_tbl.insert("", "end", iid=p["proceso"], values=(p["arrival"], p["burst"], status))

    def clear_gantt(self):
        for iid in self.gantt.get_children():
            self.gantt.item(iid, tags=())
            for col in self.gantt["columns"]:
                if col != "P": self.gantt.set(iid, col, "")

    # --- Lógica de Simulación / Repintado ---
    def on_simulate(self):
        new = []; 
        for iid in self.proc_tbl.get_children():
            vals = self.proc_tbl.item(iid, "values")
            try:
                arr = int(vals[1]); burst = int(vals[2])
                if arr < 0 or burst <= 0: raise ValueError
            except Exception:
                messagebox.showerror("Error", "Revisa: arrival>=0 y ejecucion>0"); return
            new.append({"id": 0, "proceso": vals[0], "arrival": arr, "burst": burst})
        self.data = new
        self.clear_gantt()
        self.recompute_simulation()
        self.populate_results_table()
        self.calculate_and_display_averages()
        self.t = 0
        self.pause()
        self.paint_time(0)

    def recompute_simulation(self):
        q = DEFAULT_QUANTUM
        try:
            q_try = int(self.ent_quantum.get())
            if q_try > 0: q = q_try
            else: raise ValueError
        except Exception:
            messagebox.showwarning("Quantum inválido", f"Quantum inválido, se usará {DEFAULT_QUANTUM}")
            q = DEFAULT_QUANTUM

        self.results, self.hist_ejec, self.hist_cola = round_robin(self.data, q)
        
        # Mapeo de ejecución: t -> alias del proceso (para optimizar paint_time)
        self.exec_map = {}; 
        for alias, s, e in self.hist_ejec:
            for tt in range(s, min(e, MAX_TIME + 1)): 
                self.exec_map[tt] = alias
        
        # Mapeo de estado de cola/CPU por tiempo
        self.per_time = [];
        for t in range(0, MAX_TIME+1):
            st = next((h for h in reversed(self.hist_cola) if h[0] <= t), None)
            ready = st[2] if st else []
            exec_alias = self.exec_map.get(t, None)
            self.per_time.append({"time": t, "executing": exec_alias, "ready": ready})

    def paint_time(self, t):
        if t < 0 or t > MAX_TIME or not self.per_time: return
        
        info = self.per_time[t]
        exec_alias = info["executing"]; ready = info["ready"]; colname = str(t)

        self.lbl_time.config(text=f"t = {t}"); self.lbl_cpu.config(text=f"CPU: {exec_alias if exec_alias else 'IDLE'}"); self.lbl_q.config(text=f"Cola: {ready}")
        
        # Creación del mapa de resultados para chequeo de finalización en tiempo O(1)
        results_map = {p.alias: p for p in self.results}

        # 1. Pintar Gantt
        for iid in self.gantt.get_children(): self.gantt.item(iid, tags=())

        for p_data in self.data:
            a = p_data["proceso"]
            self.gantt.set(a, colname, "") # Limpiar celda
            
            # 1. Proceso aún no ha llegado (celda vacía)
            if p_data["arrival"] > t: 
                continue

            p_result = results_map.get(a)
            
            # 2. Proceso finalizado ANTES o EN el tiempo 't' (celda vacía)
            if p_result and p_result.finish != -1 and p_result.finish <= t:
                continue # No pintar nada (celda vacía)

            # 3. Proceso Ejecutando
            if exec_alias == a:
                self.gantt.set(a, colname, "E"); self.gantt.item(a, tags=("E",))
            # 4. Proceso en cola/Listo
            elif a in ready:
                self.gantt.set(a, colname, "P"); self.gantt.item(a, tags=("P",))
            # 5. Proceso llegado, pero ni ejecutando ni en cola (Ahora 'P' por solicitud)
            else:
                self.gantt.set(a, colname, "P"); self.gantt.item(a, tags=("P",))


        # Pintar IDLE (Ahora 'P' por solicitud)
        self.gantt.set("--IDLE--", colname, "")
        if exec_alias is None and t <= MAX_TIME:
            self.gantt.set("--IDLE--", colname, "P"); self.gantt.item("--IDLE--", tags=("P",))
            
        # 2. Actualizar tabla de Estados
        for p in self.data:
            alias = p["proceso"]; self.state_tbl.item(alias, tags=())
            if p["arrival"] > t: status = f"No llegó (Llega t={p['arrival']})"
            else:
                p_result = results_map.get(alias)
                finished = p_result and p_result.finish != -1 and p_result.finish <= t
                
                if finished: status = f"Finalizado (t={p_result.finish})"
                elif exec_alias == alias: status = "▶️ EJECUTANDO"; self.state_tbl.item(alias, tags=("exec_highlight",))
                elif alias in ready: status = "⏸️ En cola (LISTO)"
                else: status = "En espera" # La tabla de estado sigue siendo más clara si dice 'En espera'
            self.state_tbl.set(alias, "status", status)


    # --- Controles de Playback ---
    def play(self):
        if self.playing: return
        # Asegurarse de recalcular si se modificó algo y no se ha simulado
        if not self.per_time: self.on_simulate() 
        self.playing = True; self._advance()

    def _advance(self):
        if not self.playing: return
        if self.t > MAX_TIME: self.pause(); return
        
        self.paint_time(self.t)
        self.t += 1
        self.after_id = self.root.after(PLAYBACK_DELAY_MS, self._advance)

    def pause(self):
        if not self.playing: return
        self.playing = False
        if self.after_id: self.root.after_cancel(self.after_id); self.after_id = None

    def step(self):
        self.pause()
        if not self.per_time: self.on_simulate()
        if self.t <= MAX_TIME:
            self.paint_time(self.t); self.t += 1

    def restart(self):
        self.pause(); self.t = 0; self.clear_gantt(); self.init_state_tbl()
        self.lbl_time.config(text="t = 0"); self.lbl_cpu.config(text="CPU: -"); self.lbl_q.config(text="Cola: []")

    # --- Resultados ---
    def populate_results_table(self):
        for iid in self.results_tbl.get_children(): self.results_tbl.delete(iid)
        for p in self.results:
            self.results_tbl.insert("", "end", iid=p.alias,
                                    values=(p.arrival, p.burst, 
                                            f"{p.wait:.2f}", f"{p.tsys_pos:.2f}", 
                                            p.finish, f"{p.tsys_vt:.2f}"))

    def calculate_and_display_averages(self):
        if not self.results:
            avg_wait = avg_tsys_vt = avg_tsys_pos = "-"
        else:
            count = len(self.results)
            avg_wait = sum(p.wait for p in self.results) / count
            avg_tsys_vt = sum(p.tsys_vt for p in self.results) / count
            avg_tsys_pos = sum(p.tsys_pos for p in self.results) / count
            avg_wait = f"{avg_wait:.2f}"; avg_tsys_vt = f"{avg_tsys_vt:.2f}"; avg_tsys_pos = f"{avg_tsys_pos:.2f}"
            
        self.lbl_avg_wait.config(text=f"Espera: {avg_wait}")
        self.lbl_avg_tsys_vt.config(text=f"Retorno (T-vt): {avg_tsys_vt}")
        self.lbl_avg_tsys_pos.config(text=f"Respuesta (T-pos): {avg_tsys_pos}")


# ----------------------------
# Run
# ----------------------------
if __name__ == "__main__":
    root = tk.Tk()
    # Habilitar redimensionamiento y maximización
    root.resizable(True, True)
    App(root)
    root.mainloop()