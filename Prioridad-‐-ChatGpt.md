```python

import tkinter as tk
from tkinter import ttk, messagebox
import random

# -----------------------
# Constantes de apariencia
# -----------------------
UNIT_PIXELS = 25   # ancho por unidad de tiempo en Gantt
GANTT_HEIGHT = 160


# -----------------------
# Clase Proceso
# -----------------------
class Process:
    def __init__(self, pid, arrival, burst, priority, color):
        self.pid = pid
        self.arrival = int(arrival)
        self.burst = int(burst)
        self.priority = int(priority)
        self.color = color

        # Campos de ejecución (se reinician antes de cada simulación)
        self.start_time = None
        self.completion = None
        self.turnaround = None
        self.waiting = None
        self.executed_units = 0   # unidades ejecutadas hasta ahora



# -----------------------
# Simulador principal
# -----------------------
class PrioritySimulator:
    def __init__(self, root):
        self.root = root
        self.root.title("Simulador de Prioridad-ChatGPT")
        self.processes = []
        self.pid_set = set()
        self.colors = [
            "#3F88C5", "#F24C00", "#7C77B9", "#44BBA4", "#F25F5C",
            "#6A4C93", "#FFB400", "#00A896", "#9A031E", "#5F0F40"
        ]

        # Estado de simulación
        self.running = False
        self.paused = False
        self.current_time = 0
        self.speed = 300  # ms por unidad
        self.current_proc = None
        self.current_exec_remaining = 0

        # Registro de jobs after() para poder cancelarlos
        self.after_jobs = set()

        # Construir UI
        self._build_ui()

    # -----------------------
    # UI
    # -----------------------
    def _build_ui(self):
        main = ttk.Frame(self.root, padding=8)
        main.pack(fill="both", expand=True)

        # Ingreso de procesos
        entry_frame = ttk.Frame(main)
        entry_frame.pack(fill="x", pady=(0,6))

        ttk.Label(entry_frame, text="PID:").grid(row=0, column=0, sticky="w")
        self.entry_pid = ttk.Entry(entry_frame, width=8)
        self.entry_pid.grid(row=0, column=1, padx=4)

        ttk.Label(entry_frame, text="AT:").grid(row=0, column=2, sticky="w")
        self.entry_arrival = ttk.Entry(entry_frame, width=8)
        self.entry_arrival.grid(row=0, column=3, padx=4)

        ttk.Label(entry_frame, text="BT:").grid(row=0, column=4, sticky="w")
        self.entry_burst = ttk.Entry(entry_frame, width=8)
        self.entry_burst.grid(row=0, column=5, padx=4)

        ttk.Label(entry_frame, text="Prioridad (0-5):").grid(row=0, column=6, sticky="w")
        self.entry_prio = ttk.Entry(entry_frame, width=8)
        self.entry_prio.grid(row=0, column=7, padx=4)

        ttk.Button(entry_frame, text="Agregar", command=self.add_process).grid(row=0, column=8, padx=6)
        ttk.Button(entry_frame, text="Eliminar seleccionado", command=self.remove_selected).grid(row=0, column=9, padx=6)
        ttk.Button(entry_frame, text="Limpiar todo", command=self.clear_all).grid(row=0, column=10, padx=6)

        # Tabla procesos
        table_frame = ttk.LabelFrame(main, text="Procesos ingresados")
        table_frame.pack(fill="both", expand=False, pady=(0,6))
        cols = ("PID", "AT", "BT", "PR")
        self.table = ttk.Treeview(table_frame, columns=cols, show="headings", height=6)
        for c in cols:
            self.table.heading(c, text=c)
            self.table.column(c, width=80, anchor="center")
        self.table.pack(fill="both", expand=True)

        # Leyenda
        legend_frame = ttk.LabelFrame(main, text="Leyenda de colores")
        legend_frame.pack(fill="x", pady=(6,6))
        self.legend_canvas = tk.Canvas(legend_frame, height=36, bg="#fafafa")
        self.legend_canvas.pack(fill="x")

        # Controles
        ctrl_frame = ttk.LabelFrame(main, text="Controles")
        ctrl_frame.pack(fill="x", pady=(6,6))
        ttk.Button(ctrl_frame, text="Iniciar", command=self.start).pack(side="left", padx=6)
        self.btn_pause = ttk.Button(ctrl_frame, text="Pausar", command=self.toggle_pause, state="normal")
        self.btn_pause.pack(side="left", padx=6)
        ttk.Button(ctrl_frame, text="Reiniciar", command=self.reset).pack(side="left", padx=6)

        ttk.Label(ctrl_frame, text="Velocidad (ms/unidad)").pack(side="left", padx=8)
        self.speed_slider = ttk.Scale(ctrl_frame, from_=100, to=1500, orient="horizontal", command=self.update_speed)
        self.speed_slider.set(self.speed)
        self.speed_slider.pack(side="left", fill="x", expand=True, padx=(0,8))

        # Gantt
        gantt_frame = ttk.LabelFrame(main, text="Diagrama de Gantt")
        gantt_frame.pack(fill="both", expand=True, pady=(6,6))
        self.gantt_canvas = tk.Canvas(gantt_frame, height=GANTT_HEIGHT, bg="white")
        self.gantt_canvas.pack(fill="both", expand=True)
        self.gantt_scroll = ttk.Scrollbar(gantt_frame, orient="horizontal", command=self.gantt_canvas.xview)
        self.gantt_scroll.pack(fill="x")
        self.gantt_canvas.configure(xscrollcommand=self.gantt_scroll.set)

        # Log
        log_frame = ttk.LabelFrame(main, text="Log de eventos")
        log_frame.pack(fill="both", expand=False, pady=(6,6))
        self.log_box = tk.Text(log_frame, height=8, state="disabled")
        self.log_box.pack(fill="both", expand=True)

        # Resultados finales
        res_frame = ttk.LabelFrame(main, text="Resultados finales")
        res_frame.pack(fill="both", expand=False, pady=(6,0))
        cols2 = ("PID", "CT", "TAT", "WT")
        self.result_table = ttk.Treeview(res_frame, columns=cols2, show="headings", height=5)
        for c in cols2:
            self.result_table.heading(c, text=c)
            self.result_table.column(c, width=100, anchor="center")
        self.result_table.pack(fill="both", expand=True)

    # -----------------------
    # Utilidades para after() (registrar/cancelar)
    # -----------------------
    def schedule(self, func, delay_ms):
        """Programa un after y registra su id para poder cancelarlo luego."""
        job = self.root.after(delay_ms, func)
        self.after_jobs.add(job)
        return job

    def cancel_all_jobs(self):
        for job in list(self.after_jobs):
            try:
                self.root.after_cancel(job)
            except Exception:
                pass
            try:
                self.after_jobs.remove(job)
            except KeyError:
                pass

    # -----------------------
    # Logging
    # -----------------------
    def log(self, msg):
        self.log_box.config(state="normal")
        self.log_box.insert("end", msg + "\n")
        self.log_box.see("end")
        self.log_box.config(state="disabled")

    # -----------------------
    # Gestión de procesos (ingreso/eliminar/limpiar)
    # -----------------------
    def add_process(self):
        pid = self.entry_pid.get().strip()
        at = self.entry_arrival.get().strip()
        bt = self.entry_burst.get().strip()
        pr = self.entry_prio.get().strip()

        # Validaciones
        if not pid:
            messagebox.showerror("Error", "PID no puede estar vacío.")
            return
        if pid in self.pid_set:
            messagebox.showerror("Error", f"PID '{pid}' ya existe.")
            return
        try:
            at_i = int(at)
            bt_i = int(bt)
            pr_i = int(pr)
        except:
            messagebox.showerror("Error", "AT, BT y Prioridad deben ser enteros.")
            return
        if at_i < 0:
            messagebox.showerror("Error", "AT debe ser >= 0.")
            return
        if bt_i < 1:
            messagebox.showerror("Error", "BT debe ser >= 1.")
            return
        if not (0 <= pr_i <= 5):
            messagebox.showerror("Error", "Prioridad debe estar entre 0 y 5.")
            return

        color = random.choice(self.colors)
        p = Process(pid, at_i, bt_i, pr_i, color)
        self.processes.append(p)
        self.pid_set.add(pid)
        self.table.insert("", "end", iid=pid, values=(pid, at_i, bt_i, pr_i))
        self.draw_legend()
        self.log(f"Proceso {pid} agregado (AT={at_i}, BT={bt_i}, P={pr_i})")

        # limpiar entradas
        self.entry_pid.delete(0, "end")
        self.entry_arrival.delete(0, "end")
        self.entry_burst.delete(0, "end")
        self.entry_prio.delete(0, "end")

    def draw_legend(self):
        self.legend_canvas.delete("all")
        x = 8
        for p in self.processes:
            self.legend_canvas.create_rectangle(x, 8, x+18, 28, fill=p.color, outline="#444")
            self.legend_canvas.create_text(x+26, 18, anchor="w", text=f"{p.pid} (P={p.priority})")
            x += 120

    def remove_selected(self):
        sel = self.table.selection()
        if not sel:
            messagebox.showinfo("Eliminar", "Seleccione un proceso en la tabla.")
            return
        pid = self.table.item(sel[0])["values"][0]

        # Si la simulación está corriendo la detenemos y limpiamos (evita fantasmas)
        self._stop_and_clean_execution_state()

        # eliminar de estructuras
        self.processes = [p for p in self.processes if p.pid != pid]
        self.pid_set.discard(pid)
        self.table.delete(sel[0])
        self.draw_legend()
        self.log(f"Proceso {pid} eliminado.")
        # aseguramos que canvas y resultados estén limpios para una siguiente ejecución
        self._clear_visuals()

    def clear_all(self):
        # detener y limpiar ejecución
        self._stop_and_clean_execution_state()

        self.processes.clear()
        self.pid_set.clear()
        for item in self.table.get_children():
            self.table.delete(item)
        self.draw_legend()
        self._clear_visuals()
        self.log("Todos los procesos han sido eliminados.")

    # -----------------------
    # Reset / stop helpers
    # -----------------------
    def _stop_and_clean_execution_state(self):
        """Cancela jobs pendientes y marca simulación como detenida."""
        self.running = False
        self.paused = False
        self.current_proc = None
        self.current_exec_remaining = 0
        self.cancel_all_jobs()

    def _clear_visuals(self):
        """Limpia canvas, resultados y log (no borra la lista de procesos a menos que clear_all lo pidiese)."""
        # Limpiar Gantt y scrollregion
        self.gantt_canvas.delete("all")
        self.gantt_canvas.configure(scrollregion=(0,0,0,0))
        # Limpiar tabla de resultados
        for item in self.result_table.get_children():
            self.result_table.delete(item)
        # Limpiar log textual
        self.log_box.config(state="normal")
        self.log_box.delete("1.0", "end")
        self.log_box.config(state="disabled")
        # Resetear tiempo
        self.current_time = 0

    # -----------------------
    # Controles
    # -----------------------
    def update_speed(self, v):
        try:
            self.speed = int(float(v))
        except:
            self.speed = 300

    def toggle_pause(self):
        if not self.running:
            return
        self.paused = not self.paused
        self.btn_pause.configure(text="Reanudar" if self.paused else "Pausar")
        self.log("Simulación pausada." if self.paused else "Simulación reanudada.")
        # Si reanudamos y no hay proceso en ejecución, lanzamos el loop principal
        if not self.paused and self.current_proc is None:
            self.schedule(self._simulate_step, 10)

    def reset(self):
        """Reiniciar la simulación pero conservar la lista de procesos."""
        self._stop_and_clean_execution_state()
        # Resetear campos de procesos
        for p in self.processes:
            p.start_time = None
            p.completion = None
            p.turnaround = None
            p.waiting = None
            p.executed_units = 0
        self._clear_visuals()
        self.log("Simulación reiniciada (procesos preservados).")
        messagebox.showinfo("Reiniciado", "Simulación reiniciada (procesos preservados).")

    # -----------------------
    # Inicio de simulación
    # -----------------------
    def start(self):
        if not self.processes:
            messagebox.showerror("Error", "Agrega procesos primero.")
            return

        # limpiar ejecuciones previas y resultados
        self._stop_and_clean_execution_state()
        self._clear_visuals()
        for item in self.result_table.get_children():
            self.result_table.delete(item)

        # reiniciar campos de proceso
        for p in self.processes:
            p.start_time = None
            p.completion = None
            p.turnaround = None
            p.waiting = None
            p.executed_units = 0

        # seleccionar orden base (no modifica el orden original de list)
        self.processes.sort(key=lambda x: x.arrival)

        self.running = True
        self.paused = False
        self.current_time = 0
        self.log("--- Simulación iniciada ---")
        self.schedule(self._simulate_step, 10)

    # -----------------------
    # Paso principal de simulación (no bloqueante)
    # -----------------------
    def _simulate_step(self):
        # Si no debe correr, salir
        if not self.running:
            return
        if self.paused:
            # re-chequear en 200 ms
            self.schedule(self._simulate_step, 200)
            return

        # Si todos terminaron -> finalizar
        if all(p.completion is not None for p in self.processes):
            self._finish()
            return

        # lista de procesos listos en t = current_time
        ready = [p for p in self.processes if p.arrival <= self.current_time and p.completion is None]
        if not ready:
            self.log(f"t={self.current_time} → CPU ociosa")
            self.current_time += 1
            self.schedule(self._simulate_step, self.speed)
            return

        # elegir por prioridad (0 mejor). desempate: arrival, pid
        nxt = sorted(ready, key=lambda x: (x.priority, x.arrival, x.pid))[0]
        self.log(f"t={self.current_time} → Iniciando {nxt.pid} (P={nxt.priority})")
        # marcar inicio si es la primera vez
        if nxt.start_time is None:
            nxt.start_time = self.current_time

        # establecer ejecución unit a unit (no preemptiva: ejecuta hasta burst completa)
        self.current_proc = nxt
        self.current_exec_remaining = nxt.burst - nxt.executed_units
        # Lanzar ejecución por unidades
        self._execute_unit()

    # -----------------------
    # Ejecutar una unidad de la CPU para el proceso actual (no-bloqueante)
    # -----------------------
    def _execute_unit(self):
        # salidas rápidas
        if not self.running:
            return
        if self.paused:
            # reintentar en 200 ms
            self.schedule(self._execute_unit, 200)
            return
        if self.current_proc is None:
            # No hay proceso en ejecución, volver al loop principal
            self.schedule(self._simulate_step, 10)
            return

        # Dibujar 1 unidad en Gantt para current_time (antes de incrementar tiempo)
        p = self.current_proc
        x1 = self.current_time * UNIT_PIXELS
        x2 = x1 + UNIT_PIXELS
        y0 = 20
        y1 = 70
        # rectángulo
        self.gantt_canvas.create_rectangle(x1, y0, x2, y1, fill=p.color, outline="#222")
        self.gantt_canvas.create_text((x1+x2)//2, (y0+y1)//2, text=p.pid, font=("Segoe UI", 9, "bold"))
        # actualizar scrollregion y scrollear al final
        bbox = self.gantt_canvas.bbox("all")
        if bbox:
            self.gantt_canvas.configure(scrollregion=bbox)
            # mover vista al final (mantener centrado)
            try:
                total_width = bbox[2] - bbox[0]
                view_w = self.gantt_canvas.winfo_width() or 200
                # mover de forma que la posición actual esté visible
                frac = max(0.0, min(1.0, (x1 - view_w/2) / max(1, total_width)))
                self.gantt_canvas.xview_moveto(frac)
            except Exception:
                pass

        # avanzar 1 unidad
        p.executed_units += 1
        self.current_exec_remaining -= 1
        self.current_time += 1

        # log de unidad
        self.log(f"t={self.current_time} → {p.pid} ejecutado (restan {p.burst - p.executed_units})")

        if self.current_exec_remaining <= 0:
            # proceso terminado
            p.completion = self.current_time
            p.turnaround = p.completion - p.arrival
            p.waiting = p.turnaround - p.burst
            self.log(f"t={self.current_time} → {p.pid} finalizado (CT={p.completion})")
            # limpiar estado actual y volver a main loop pronto
            self.current_proc = None
            self.current_exec_remaining = 0
            self.schedule(self._simulate_step, 20)
            return
        else:
            # continuar la siguiente unidad del mismo proceso (no preemptiva)
            self.schedule(self._execute_unit, self.speed)

    # -----------------------
    # Finalizar y mostrar resultados
    # -----------------------
    def _finish(self):
        # finalizar y mostrar resultados
        self.running = False
        total_tat = 0
        total_wt = 0
        n = len(self.processes) if self.processes else 1

        # limpiar tabla de resultados previa
        for item in self.result_table.get_children():
            self.result_table.delete(item)

        for p in self.processes:
            # si no se completó (caso borde), asignar current_time
            if p.completion is None:
                p.completion = self.current_time
                p.turnaround = p.completion - p.arrival
                p.waiting = p.turnaround - p.burst
            self.result_table.insert("", "end", values=(p.pid, p.completion, p.turnaround, p.waiting))
            total_tat += p.turnaround
            total_wt += p.waiting

        prom_tat = total_tat / n
        prom_wt = total_wt / n
        self.log(f"--- Simulación finalizada. Promedio TAT = {prom_tat:.2f}, Promedio WT = {prom_wt:.2f} ---")
        messagebox.showinfo("Simulación finalizada", f"Promedio TAT: {prom_tat:.2f}\nPromedio WT: {prom_wt:.2f}")

    # -----------------------
    # Utilidades de limpieza final
    # -----------------------
    def on_close(self):
        # cancelar jobs y cerrar
        self.cancel_all_jobs()
        self.root.destroy()


# -----------------------
# MAIN
# -----------------------
if __name__ == "__main__":
    root = tk.Tk()
    app = PrioritySimulator(root)
    # asegurar cierre limpio
    root.protocol("WM_DELETE_WINDOW", app.on_close)
    root.mainloop()