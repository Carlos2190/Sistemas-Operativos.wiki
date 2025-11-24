
```python

# -*- coding: utf-8 -*-
"""
RR.py — Simulador Round Robin (Versión corregida y optimizada por Grok)
Características:
- Editor completo de procesos (agregar, modificar, eliminar)
- Quantum configurable
- Diagrama de Gantt de 0 a 30 con colores implícitos (E=ejecutando, P=listo, -=IDLE)
- Controles: Play / Pausa / Paso a paso / Reiniciar
- Tabla de resultados precisa (espera, T, T/S)
- Manejo correcto de tiempos IDLE y llegadas simultáneas
"""

import collections
from dataclasses import dataclass
import tkinter as tk
from tkinter import ttk, messagebox

# =========================================================
# CONFIGURACIÓN
# =========================================================
DEFAULT_PROCESS_DATA = [                     # Datos de ejemplo
    {'id': 1, 'proceso': 'A', 'arrival': 1, 'burst': 6},
    {'id': 2, 'proceso': 'B', 'arrival': 5, 'burst': 3},
    {'id': 3, 'proceso': 'C', 'arrival': 0, 'burst': 3},
]
DEFAULT_QUANTUM = 3
MAX_TIME = 30                                # Gantt hasta el tiempo 30
COLOR_BG = "#f7f7f7"
COLOR_EXEC = "#4f46e5"   # índigo (ejecutando)
COLOR_READY = "#facc15"  # amarillo (listo)
COLOR_IDLE = "#e5e7eb"   # gris claro (CPU idle)

# =========================================================
# MODELO DE DATOS
# =========================================================
@dataclass
class Proceso:
    alias: str              # Nombre del proceso (A, B, C...)
    arrival: int            # Tiempo de llegada
    burst: int              # Ráfaga original
    remaining: int = None   # Tiempo restante (se inicializa en __post_init__)
    finish: int = -1        # Tiempo de finalización
    wait: float = 0.0       # Tiempo de espera
    tsys_vt: float = 0.0    # Tiempo de vuelta (T = finish - arrival)
    tsys_pos: float = 0.0   # Tiempo de respuesta normalizado (T/S)

    def __post_init__(self):
        self.remaining = self.burst                     # Al crear el proceso, remaining = burst

    def finalize(self, finish_time: int):
        """Se llama cuando el proceso termina"""
        self.finish = finish_time
        self.tsys_vt = finish_time - self.arrival       # T = F - L
        self.wait = self.tsys_vt - self.burst           # E = T - S
        self.tsys_pos = self.tsys_vt / self.burst if self.burst > 0 else 0

# =========================================================
# ALGORITMO ROUND ROBIN (CORREGIDO Y OPTIMIZADO)
# =========================================================
def round_robin(data, quantum):
    # Crear objetos Proceso
    procs = [Proceso(p['proceso'], p['arrival'], p['burst']) for p in data]
    pendientes = sorted(procs, key=lambda x: x.arrival)   # Procesos que aún no llegaron
    cola = collections.deque()                            # Cola de listos
    t = 0                                                 # Tiempo actual
    historial_ejec = []   # (alias_o_IDLE, inicio, fin) → para Gantt
    historial_cola = []   # (tiempo, ejecutando_alias, [lista de listos])
    completados = []

    def registrar(time, ejecutando=None):
        """Registra el estado de la cola en un instante dado (evita duplicados)"""
        exec_alias = ejecutando.alias if ejecutando else None
        ready = [p.alias for p in cola]
        # Solo guardamos si cambió algo relevante
        if not historial_cola or historial_cola[-1][0] != time or historial_cola[-1][1] != exec_alias:
            historial_cola.append((time, exec_alias, ready.copy()))

    # Cargar procesos que llegan en t=0
    while pendientes and pendientes[0].arrival <= t:
        cola.append(pendientes.pop(0))
    registrar(t)

    # Bucle principal
    while len(completados) < len(procs):
        # Si no hay nada en cola → IDLE o avanzar al siguiente arrival
        if not cola:
            if not pendientes:
                break
            next_arr = pendientes[0].arrival
            if next_arr > t:
                historial_ejec.append(("--IDLE--", t, next_arr))
                t = next_arr
            while pendientes and pendientes[0].arrival <= t:
                cola.append(pendientes.pop(0))
            registrar(t)
            continue

        # Tomar el primer proceso de la cola
        cur = cola.popleft()
        tq = min(cur.remaining, quantum)      # Tiempo que va a ejecutar en este turno
        start = t
        t += tq
        cur.remaining -= tq

        # Guardar ejecución en Gantt
        historial_ejec.append((cur.alias, start, t))

        # Registrar estado al inicio del quantum
        registrar(start, cur)

        # Llegadas durante este quantum
        while pendientes and pendientes[0].arrival < t:
            nuevo = pendientes.pop(0)
            cola.append(nuevo)
            registrar(nuevo.arrival, cur)     # Momento exacto de llegada

        # ¿Terminó?
        if cur.remaining == 0:
            cur.finalize(t)
            completados.append(cur)
        else:
            cola.append(cur)                  # Vuelve al final de la cola

        # Registrar estado al final del quantum
        registrar(t)

    completados.sort(key=lambda x: x.alias)
    return completados, historial_ejec, historial_cola

# =========================================================
# INTERFAZ GRÁFICA (Clase App)
# =========================================================
class App:
    def __init__(self, root):
        self.root = root
        root.title("Round Robin — Simulador (Gantt 0..30)")
        root.geometry("1250x800")
        root.configure(bg=COLOR_BG)

        self.data = [{"id": p["id"], "proceso": p["proceso"], "arrival": p["arrival"], "burst": p["burst"]}
                     for p in DEFAULT_PROCESS_DATA]
        self.results = []
        self.hist_ejec = []
        self.hist_cola = []
        self.exec_map = {}          # t → proceso que ejecuta en ese instante
        self.per_time = []          # Información por cada unidad de tiempo (para animación)
        self.t = 0
        self.playing = False
        self.after_id = None

        self.build_ui()
        self.refresh_proc_tbl()

    # ---------------------------------------------------------
    # Construcción de la interfaz
    # ---------------------------------------------------------
    def build_ui(self):
        # Barra superior (tiempo, CPU, cola)
        top = tk.Frame(self.root, bg=COLOR_BG)
        top.pack(fill="x", padx=10, pady=8)
        self.lbl_time = tk.Label(top, text="t = 0", font=("Arial", 14, "bold"), bg=COLOR_BG, fg="#1f2937")
        self.lbl_cpu = tk.Label(top, text="CPU: -", font=("Arial", 12), bg=COLOR_BG)
        self.lbl_q = tk.Label(top, text="Cola: []", font=("Arial", 12), bg=COLOR_BG)
        self.lbl_time.pack(side="left", padx=10)
        self.lbl_cpu.pack(side="left", padx=20)
        self.lbl_q.pack(side="left", padx=20)

        main = tk.Frame(self.root, bg=COLOR_BG)
        main.pack(fill="both", expand=True, padx=10, pady=5)

        # === Panel izquierdo: Editor de procesos ===
        left = tk.Frame(main, bg=COLOR_BG)
        left.pack(side="left", fill="y", padx=(0, 10))

        # Editor
        frm = tk.LabelFrame(left, text=" Editor de Procesos ", bg=COLOR_BG, font=("Arial", 10, "bold"))
        frm.pack(fill="x", pady=5, padx=5)
        headers = ["Proceso:", "Llegada:", "Ejecución:"]
        for i, h in enumerate(headers):
            tk.Label(frm, text=h, bg=COLOR_BG).grid(row=0, column=i*2, padx=5, pady=6)

        self.ent_proc = tk.Entry(frm, width=8, font=("Arial", 10))
        self.ent_arr = tk.Entry(frm, width=8, font=("Arial", 10))
        self.ent_burst = tk.Entry(frm, width=8, font=("Arial", 10))
        self.ent_proc.grid(row=0, column=1, padx=5)
        self.ent_arr.grid(row=0, column=3, padx=5)
        self.ent_burst.grid(row=0, column=5, padx=5)

        btns = tk.Frame(frm, bg=COLOR_BG)
        btns.grid(row=1, column=0, columnspan=6, pady=8)
        tk.Button(btns, text="Agregar", command=self.add_process, bg="#10b981", fg="white").grid(row=0, column=0, padx=4)
        tk.Button(btns, text="Actualizar", command=self.update_process, bg="#3b82f6", fg="white").grid(row=0, column=1, padx=4)
        tk.Button(btns, text="Eliminar", command=self.delete_process, bg="#ef4444", fg="white").grid(row=0, column=2, padx=4)
        tk.Button(btns, text="Simular", command=self.on_simulate, bg="#8b5cf6", fg="white", font=("Arial", 10, "bold")).grid(row=0, column=3, padx=15)

        # Quantum
        qf = tk.Frame(left, bg=COLOR_BG)
        qf.pack(fill="x", pady=10, padx=5)
        tk.Label(qf, text="Quantum:", bg=COLOR_BG, font=("Arial", 11)).pack(side="left", padx=5)
        self.ent_quantum = tk.Entry(qf, width=6, font=("Arial", 11), justify="center")
        self.ent_quantum.pack(side="left")
        self.ent_quantum.insert(0, str(DEFAULT_QUANTUM))

        # Tabla de procesos
        tk.Label(left, text="Lista de Procesos", bg=COLOR_BG, font=("Arial", 11, "bold")).pack(anchor="w", padx=5, pady=(10, 2))
        cols = ("proceso", "arrival", "burst")
        self.proc_tbl = ttk.Treeview(left, columns=cols, show="headings", height=14)
        self.proc_tbl.heading("proceso", text="Proceso")
        self.proc_tbl.heading("arrival", text="Llegada")
        self.proc_tbl.heading("burst", text="Ráfaga")
        for c in cols:
            self.proc_tbl.column(c, width=90, anchor="center")
        self.proc_tbl.pack(fill="both", expand=True, padx=5)
        self.proc_tbl.bind("<<TreeviewSelect>>", self.load_selected_process)

        # === Panel derecho ===
        right = tk.Frame(main, bg=COLOR_BG)
        right.pack(side="left", fill="both", expand=True)

        # Gantt
        gantt_cols = ["P"] + [str(i) for i in range(MAX_TIME + 1)]
        self.gantt = ttk.Treeview(right, columns=gantt_cols, show="headings", height=14)
        self.gantt.heading("P", text="P")
        self.gantt.column("P", width=60, anchor="center")
        for c in gantt_cols[1:]:
            self.gantt.heading(c, text=c)
            self.gantt.column(c, width=26, anchor="center")
        self.gantt.pack(fill="x", pady=(0, 8), padx=5)

        # Botones de control
        ctl = tk.Frame(right, bg=COLOR_BG)
        ctl.pack(pady=6)
        tk.Button(ctl, text="Play", command=self.play, width=10, bg="#10b981", fg="white").grid(row=0, column=0, padx=5)
        tk.Button(ctl, text="Pausa", command=self.pause, width=10, bg="#f59e0b", fg="white").grid(row=0, column=1, padx=5)
        tk.Button(ctl, text="Paso", command=self.step, width=10, bg="#3b82f6", fg="white").grid(row=0, column=2, padx=5)
        tk.Button(ctl, text="Reiniciar", command=self.restart, width=10, bg="#6b7280", fg="white").grid(row=0, column=3, padx=5)

        # Estado en tiempo real
        stf = tk.LabelFrame(right, text=" Estado en tiempo real ", bg=COLOR_BG)
        stf.pack(fill="both", pady=8, padx=5, expand=True)
        self.state_tbl = ttk.Treeview(stf, columns=("arrival","burst","status"), show="headings", height=10)
        self.state_tbl.heading("arrival", text="Lleg")
        self.state_tbl.heading("burst", text="Burst")
        self.state_tbl.heading("status", text="Estado actual")
        for c in ("arrival","burst","status"):
            self.state_tbl.column(c, anchor="center")
        self.state_tbl.pack(fill="both", expand=True, padx=5, pady=5)

        # Resultados finales
        resf = tk.LabelFrame(right, text=" Resultados finales ", bg=COLOR_BG)
        resf.pack(fill="both", pady=8, padx=5, expand=True)
        res_cols = ("Llegada","CPU","Espera","T-pos","Final","T-vuelta")
        self.results_tbl = ttk.Treeview(resf, columns=res_cols, show="headings", height=8)
        for c in res_cols:
            self.results_tbl.heading(c, text=c)
            self.results_tbl.column(c, width=90, anchor="center")
        self.results_tbl.pack(fill="both", expand=True, padx=5, pady=5)

    # ---------------------------------------------------------
    # Métodos auxiliares del editor
    # ---------------------------------------------------------
    def refresh_proc_tbl(self):
        for i in self.proc_tbl.get_children():
            self.proc_tbl.delete(i)
        for p in sorted(self.data, key=lambda x: x["proceso"]):
            self.proc_tbl.insert("", "end", iid=p["proceso"], values=(p["proceso"], p["arrival"], p["burst"]))
        self.sync_gantt_rows()
        self.init_state_tbl()

    def sync_gantt_rows(self):
        current = set(self.gantt.get_children())
        needed = {p["proceso"] for p in self.data}
        for iid in current - needed - {"--IDLE--"}:
            self.gantt.delete(iid)
        for p in self.data:
            if p["proceso"] not in current:
                vals = [p["proceso"]] + [""] * (MAX_TIME + 1)
                self.gantt.insert("", "end", iid=p["proceso"], values=vals)
        if "--IDLE--" not in current:
            vals = ["--IDLE--"] + [""] * (MAX_TIME + 1)
            self.gantt.insert("", "end", iid="--IDLE--", values=vals)

    def load_selected_process(self, event):
        sel = self.proc_tbl.selection()
        if not sel: return
        iid = sel[0]
        vals = self.proc_tbl.item(iid, "values")
        self.ent_proc.delete(0, tk.END)
        self.ent_arr.delete(0, tk.END)
        self.ent_burst.delete(0, tk.END)
        self.ent_proc.insert(0, vals[0])
        self.ent_arr.insert(0, vals[1])
        self.ent_burst.insert(0, vals[2])

    def add_process(self):
        proc = self.ent_proc.get().strip().upper()
        try:
            arr = int(self.ent_arr.get())
            burst = int(self.ent_burst.get())
            if not proc or arr < 0 or burst <= 0:
                raise ValueError
            if any(p["proceso"] == proc for p in self.data):
                messagebox.showerror("Error", "Ya existe un proceso con ese nombre.")
                return
            self.data.append({"id": len(self.data)+1, "proceso": proc, "arrival": arr, "burst": burst})
            self.refresh_proc_tbl()
            self.ent_proc.delete(0, tk.END); self.ent_arr.delete(0, tk.END); self.ent_burst.delete(0, tk.END)
        except:
            messagebox.showerror("Error", "Proceso (letra), Llegada ≥0, Ráfaga >0")

    def update_process(self):
        sel = self.proc_tbl.selection()
        if not sel:
            messagebox.showwarning("Seleccionar", "Selecciona un proceso para actualizar")
            return
        old_name = sel[0]
        new_name = self.ent_proc.get().strip().upper()
        try:
            arr = int(self.ent_arr.get())
            burst = int(self.ent_burst.get())
            if not new_name or arr < 0 or burst <= 0:
                raise ValueError
            if new_name != old_name and any(p["proceso"] == new_name for p in self.data):
                messagebox.showerror("Error", "Nombre ya existe")
                return
            for p in self.data:
                if p["proceso"] == old_name:
                    p["proceso"] = new_name
                    p["arrival"] = arr
                    p["burst"] = burst
                    break
            self.refresh_proc_tbl()
        except:
            messagebox.showerror("Error", "Datos inválidos")

    def delete_process(self):
        sel = self.proc_tbl.selection()
        if not sel:
            messagebox.showwarning("Seleccionar", "Selecciona un proceso para eliminar")
            return
        if messagebox.askyesno("Confirmar", f"¿Eliminar proceso {sel[0]}?"):
            self.data = [p for p in self.data if p["proceso"] != sel[0]]
            self.refresh_proc_tbl()

    # ---------------------------------------------------------
    # Simulación y animación
    # ---------------------------------------------------------
    def get_quantum(self):
        try:
            q = int(self.ent_quantum.get())
            if q > 0: return q
        except: pass
        messagebox.showwarning("Quantum", f"Valor inválido → se usa {DEFAULT_QUANTUM}")
        self.ent_quantum.delete(0, tk.END)
        self.ent_quantum.insert(0, str(DEFAULT_QUANTUM))
        return DEFAULT_QUANTUM

    def on_simulate(self):
        # Recargar datos desde la tabla
        new_data = []
        for iid in self.proc_tbl.get_children():
            vals = self.proc_tbl.item(iid, "values")
            try:
                arr = int(vals[1])
                burst = int(vals[2])
                if arr < 0 or burst <= 0: raise ValueError
                new_data.append({"proceso": vals[0], "arrival": arr, "burst": burst})
            except:
                messagebox.showerror("Error", f"Datos inválidos en proceso {vals[0]}")
                return
        self.data = new_data
        quantum = self.get_quantum()
        self.results, self.hist_ejec, self.hist_cola = round_robin(self.data, quantum)
        self.build_execution_map()
        self.build_per_time_info()
        self.populate_results_table()
        self.clear_gantt()
        self.sync_gantt_rows()
        self.init_state_tbl()
        self.restart()

    def build_execution_map(self):
        self.exec_map = {}
        for alias, s, e in self.hist_ejec:
            if alias == "--IDLE--": continue
            for tt in range(s, e):
                self.exec_map[tt] = alias

    def build_per_time_info(self):
        self.per_time = []
        for t in range(MAX_TIME + 1):
            state = None
            for entry in reversed(self.hist_cola):
                if entry[0] <= t:
                    state = entry
                    break
            if state:
                exec_alias = state[1]
                ready = state[2]
            else:
                exec_alias = None
                ready = []
            self.per_time.append({"time": t, "executing": exec_alias, "ready": ready})

    def populate_results_table(self):
        for i in self.results_tbl.get_children():
            self.results_tbl.delete(i)
        for p in self.results:
            self.results_tbl.insert("", "end", values=(
                p.arrival, p.burst, f"{p.wait:.2f}", f"{p.tsys_pos:.2f}", p.finish, f"{p.tsys_vt:.2f}"
            ))

    def init_state_tbl(self):
        for i in self.state_tbl.get_children():
            self.state_tbl.delete(i)
        for p in self.data:
            status = "No llegó" if p["arrival"] > 0 else "Listo"
            self.state_tbl.insert("", "end", iid=p["proceso"], values=(p["arrival"], p["burst"], status))

    def clear_gantt(self):
        for iid in self.gantt.get_children():
            for col in self.gantt["columns"][1:]:
                self.gantt.set(iid, col, "")

    def paint_time(self, t):
        if t > MAX_TIME: return
        info = self.per_time[t]
        exec_alias = info["executing"]
        ready = info["ready"]

        self.lbl_time.config(text=f"t = {t}")
        self.lbl_cpu.config(text=f"CPU: {exec_alias or '-'}")
        self.lbl_q.config(text=f"Cola: {ready}")

        # Actualizar tabla de estado en tiempo real
        for p_data in self.data:
            alias = p_data["proceso"]
            arr = p_data["arrival"]
            if arr > t:
                status = "No llegó"
            elif arr == t:
                status = "Llegó"
            elif exec_alias == alias:
                status = "Ejecutando"
            elif alias in ready:
                status = "En cola"
            else:
                finished = any(r.alias == alias and r.finish <= t for r in self.results)
                status = "Terminado" if finished else "Esperando"
            try:
                self.state_tbl.set(alias, "status", status)
            except: pass

        # Pintar Gantt
        col = str(t)
        for p_data in self.data:
            alias = p_data["proceso"]
            if p_data["arrival"] > t: continue
            if exec_alias == alias:
                self.gantt.set(alias, col, "E")      # Ejecutando
            elif alias in ready:
                self.gantt.set(alias, col, "P")      # Listo (en cola)
        if exec_alias is None:
            self.gantt.set("--IDLE--", col, "-")        # CPU ociosa

    # ---------------------------------------------------------
    # Controles de reproducción
    # ---------------------------------------------------------
    def play(self):
        if self.playing or not self.per_time: return
        self.playing = True
        self._advance()

    def _advance(self):
        if not self.playing or self.t > MAX_TIME:
            self.pause()
            return
        self.paint_time(self.t)
        self.t += 1
        self.after_id = self.root.after(700, self._advance)   # 0.7 segundos por unidad

    def pause(self):
        self.playing = False
        if self.after_id:
            self.root.after_cancel(self.after_id)
            self.after_id = None

    def step(self):
        self.pause()
        if not self.per_time:
            self.on_simulate()
        if self.t <= MAX_TIME:
            self.paint_time(self.t)
            self.t += 1

    def restart(self):
        self.pause()
        self.t = 0
        self.clear_gantt()
        self.lbl_time.config(text="t = 0")
        self.lbl_cpu.config(text="CPU: -")
        self.lbl_q.config(text="Cola: []")
        if self.per_time:
            self.init_state_tbl()
            self.paint_time(0)

# =========================================================
# EJECUCIÓN
# =========================================================
if __name__ == "__main__":
    root = tk.Tk()
    app = App(root)
    root.mainloop()