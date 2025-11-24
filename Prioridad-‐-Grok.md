 ```python


import tkinter as tk
from tkinter import ttk, messagebox

# Paleta de colores para los procesos
PALETTE = ["#FF6B6B","#4ECDC4","#45B7D1","#96CEB4","#FECA57","#DDA0DD","#98D8C8","#F7DC6F"]

# Cada unidad de tiempo = 56 píxeles en el diagrama de Gantt
UNIT = 56

# Velocidad inicial de la animación (ms)
DELAY = 450


class Process:
    """Representa un proceso del sistema operativo"""
    def __init__(self, pid, at, bt, pri, color):
        self.pid = pid          # Ej: P1, A, PROC1...
        self.at = at            # Arrival Time  → tiempo de llegada
        self.bt = bt            # Burst Time    → tiempo total de CPU necesario
        self.pri = pri          # Prioridad (0 = máxima prioridad)
        self.color = color      # Color en el diagrama de Gantt
        self.rem = bt           # Tiempo restante por ejecutar
        self.ct = None          # Completion Time
        self.tat = None         # Turnaround Time
        self.wt = None          # Waiting Time
        self.arrived = False    # Para la animación de llegada
        self.offset = 0         # Desplazamiento cuando llegan varios al mismo tiempo

    def reset(self):
        """Prepara el proceso para una nueva simulación"""
        self.rem = self.bt
        self.ct = self.tat = self.wt = None
        self.arrived = False


class App:
    def __init__(self, root):
        self.root = root
        root.title("Simulador Prioridad No Apropiativa - Grok")
        root.geometry("1400x860")
        root.configure(bg="#f8f9fa")

        self.procs = []         # Lista de todos los procesos
        self.time = 0           # Tiempo actual de la simulación
        self.current = None     # Proceso que está ejecutándose ahora
        self.running = False
        self.paused = False
        self.delay = DELAY

        self.build_ui()

    def build_ui(self):
        # ==================== PANEL IZQUIERDO ====================
        left = tk.Frame(self.root, bg="white", padx=15, pady=15, relief="raised", bd=2)
        left.pack(side="left", fill="y")

        tk.Label(left, text="AGREGAR PROCESO", font=("Arial", 14, "bold"), bg="white").pack(pady=(0,15))

        # Formulario
        f = tk.Frame(left, bg="white")
        f.pack(pady=10)
        self.entries = []

        labels = ["PID:", "Arrival Time (AT):", "Burst Time (BT):", "Prioridad (0-5):"]
        for i, text in enumerate(labels):
            tk.Label(f, text=text, bg="white", width=20, anchor="e").grid(row=i, column=0, padx=5, pady=6)
            e = tk.Entry(f, width=12, font=("Arial", 11))
            e.grid(row=i, column=1, padx=5, pady=6)
            self.entries.append(e)

        tk.Label(f, text="(0 = mayor prioridad)", bg="white", fg="gray").grid(row=4, column=0, columnspan=2, pady=5)

        ttk.Button(f, text="AGREGAR PROCESO", command=self.add_process).grid(row=5, column=0, columnspan=2, pady=15)

        # Botones adicionales
        ttk.Button(left, text="Eliminar seleccionado", command=self.delete).pack(fill="x", pady=4)
        ttk.Button(left, text="Limpiar todo", command=self.clear_all).pack(fill="x", pady=4)

        # Tabla de procesos
        cols = ("PID","AT","BT","PRI")
        self.tree = ttk.Treeview(left, columns=cols, show="headings", height=12)
        for col in cols:
            self.tree.heading(col, text=col)
            self.tree.column(col, width=90, anchor="center")
        self.tree.pack(pady=12)

        # Leyenda de colores
        self.legend = tk.Frame(left, bg="white")
        self.legend.pack(pady=8, fill="x")

        # Controles de simulación
        ctrl = tk.Frame(left, bg="white")
        ctrl.pack(pady=20)
        ttk.Button(ctrl, text="INICIAR", command=self.start).pack(side="left", padx=8)
        self.btn_pause = ttk.Button(ctrl, text="PAUSAR", state="disabled", command=self.pause)
        self.btn_pause.pack(side="left", padx=8)
        ttk.Button(ctrl, text="REINICIAR", command=self.reset).pack(side="left", padx=8)

        # Control de velocidad
        tk.Label(left, text="Velocidad de animación:", bg="white", font=("Arial",10)).pack(anchor="w", pady=(15,0))
        ttk.Scale(left, from_=50, to=1500, command=lambda v: self.update_speed(int(float(v)))).pack(fill="x", pady=5)
        self.speed_label = tk.Label(left, text=f"{DELAY} ms", bg="white")
        self.speed_label.pack()

        # ==================== PANEL DERECHO ====================
        right = tk.Frame(self.root, bg="white", padx=15, pady=15, relief="raised", bd=2)
        right.pack(side="right", fill="both", expand=True)

        # Log de eventos
        tk.Label(right, text="LOG DE EVENTOS", font=("Arial", 13, "bold"), bg="white").pack(anchor="w")
        self.log = tk.Text(right, height=12, font=("Consolas", 10), bg="#f0f0f0")
        self.log.pack(fill="x", pady=10)

        # Diagrama de Gantt
        tk.Label(right, text="DIAGRAMA DE GANTT", font=("Arial", 13, "bold"), bg="white").pack(anchor="w", pady=(25,8))

        canvas_frame = tk.Frame(right)
        canvas_frame.pack(fill="both", expand=True)

        self.canvas = tk.Canvas(canvas_frame, bg="#fff8e7", height=340)
        hsb = ttk.Scrollbar(canvas_frame, orient="horizontal", command=self.canvas.xview)
        vsb = ttk.Scrollbar(canvas_frame, orient="vertical", command=self.canvas.yview)
        self.canvas.configure(xscrollcommand=hsb.set, yscrollcommand=vsb.set)

        hsb.pack(side="bottom", fill="x")
        vsb.pack(side="right", fill="y")
        self.canvas.pack(side="left", fill="both", expand=True)

        # Dibujar línea de tiempo base
        self.canvas.create_line(10, 140, 10000, 140, fill="#555", width=3)
        for t in range(0, 201, 5):
            x = 10 + t * UNIT
            self.canvas.create_line(x, 134, x, 146, fill="#aaa")
            if t % 20 == 0:
                self.canvas.create_text(x, 160, text=str(t), fill="#333", font=("Arial",9))

        # Tabla de resultados
        tk.Label(right, text="RESULTADOS FINALES", font=("Arial", 13, "bold"), bg="white").pack(anchor="w", pady=(25,5))
        result_cols = ("PID","AT","BT","PRI","CT","TAT","WT")
        self.result_tree = ttk.Treeview(right, columns=result_cols, show="headings", height=9)
        for col in result_cols:
            self.result_tree.heading(col, text=col)
            self.result_tree.column(col, width=85, anchor="center")
        self.result_tree.pack(fill="x")

    # ===================================================================
    # FUNCIONES DE LA APLICACIÓN
    # ===================================================================

    def update_speed(self, value):
        self.delay = value
        self.speed_label.config(text=f"{value} ms")

    def add_process(self):
        try:
            pid = self.entries[0].get().strip().upper()
            at = int(self.entries[1].get() or "0")
            bt = int(self.entries[2].get())
            pri = int(self.entries[3].get())

            if not pid:
                messagebox.showerror("Error", "El PID es obligatorio")
                return
            if any(p.pid == pid for p in self.procs):
                messagebox.showerror("Error", "PID duplicado")
                return
            if at < 0 or bt < 1 or pri not in range(6):
                messagebox.showerror("Error", "Valores inválidos\nPrioridad debe estar entre 0 y 5")
                return

            color = PALETTE[len(self.procs) % len(PALETTE)]
            p = Process(pid, at, bt, pri, color)
            self.procs.append(p)

            self.tree.insert("", "end", values=(pid, at, bt, pri))
            tk.Label(self.legend, text=f" {pid}(P{pri}) ", bg=color, fg="black", font=("Arial",9,"bold")).pack(side="left", padx=3)

            for e in self.entries:
                e.delete(0, tk.END)

            self.log.insert("end", f"Proceso {pid} agregado (AT={at}, BT={bt}, Pri={pri})\n")
            self.log.see("end")

        except ValueError:
            messagebox.showerror("Error", "Ingresa solo números en AT, BT y Prioridad")

    def delete(self):
        sel = self.tree.selection()
        if not sel:
            messagebox.showinfo("Info", "Selecciona un proceso de la tabla")
            return
        pid = self.tree.item(sel[0])["values"][0]
        if messagebox.askyesno("Confirmar", f"¿Eliminar {pid}?"):
            self.procs = [p for p in self.procs if p.pid != pid]
            self.tree.delete(sel[0])
            for widget in self.legend.winfo_children():
                if pid in widget.cget("text"):
                    widget.destroy()
                    break
            self.log.insert("end", f"Proceso {pid} eliminado\n")
            self.log.see("end")

    def clear_all(self):
        if self.running and not messagebox.askyesno("Atención", "Simulación en curso.\n¿Detener y limpiar todo?"):
            return
        if messagebox.askyesno("Limpiar", "¿Borrar todos los procesos?"):
            for p in self.procs:
                p.reset()
            self.procs.clear()
            self.tree.delete(*self.tree.get_children())
            self.legend.winfo_children()[0:]  # vacía la leyenda
            for w in self.legend.winfo_children(): w.destroy()
            self.log.delete(1.0, "end")
            self.result_tree.delete(*self.result_tree.get_children())
            self.canvas.delete("all")
            self.running = False
            self.time = 0
            self.current = None
            self.draw_timeline()
            self.log.insert("end", "Todo limpiado\n")

    def draw_timeline(self):
        self.canvas.create_line(10, 140, 10000, 140, fill="#555", width=3)
        for t in range(0, 201, 5):
            x = 10 + t * UNIT
            self.canvas.create_line(x, 134, x, 146, fill="#aaa")
            if t % 20 == 0:
                self.canvas.create_text(x, 160, text=str(t), fill="#333")

    def get_ready_processes(self):
        return [p for p in self.procs if p.at <= self.time and p.rem > 0]

    def select_next_process(self):
        ready = self.get_ready_processes()
        if not ready:
            return None
        # Menor prioridad numérica = mayor prioridad real
        return min(ready, key=lambda p: (p.pri, p.at, p.pid))

    def start(self):
        if not self.procs:
            messagebox.showwarning("Error", "Agrega al menos un proceso")
            return
        if self.running:
            return

        for p in self.procs:
            p.reset()

        self.time = 0
        self.current = None
        self.running = True
        self.paused = False
        self.btn_pause.config(state="normal")

        self.log.delete(1.0, "end")
        self.result_tree.delete(*self.result_tree.get_children())
        self.canvas.delete("all")
        self.draw_timeline()

        self.log.insert("end", "=== SIMULACIÓN INICIADA ===\n")
        self.tick()

    def pause(self):
        self.paused = not self.paused
        self.btn_pause.config(text="REANUDAR" if self.paused else "PAUSAR")

    def reset(self):
        self.running = False
        self.paused = False
        self.btn_pause.config(state="disabled", text="PAUSAR")
        self.time = 0
        self.current = None
        self.canvas.delete("all")
        self.log.delete(1.0, "end")
        self.result_tree.delete(*self.result_tree.get_children())

    def tick(self):
        if not self.running or self.paused:
            if self.paused:
                self.root.after(100, self.tick)
            return

        # Llegadas en este instante
        arrivals = [p for p in self.procs if p.at == self.time and not p.arrived]
        if arrivals:
            base_x = 10 + self.time * UNIT + UNIT // 2
            offset_step = 40
            start_offset = -(len(arrivals)-1) * offset_step // 2
            for i, p in enumerate(arrivals):
                x = base_x + start_offset + i * offset_step
                self.animate_arrival(p, x)
                p.arrived = True
                self.log.insert("end", f"[t={self.time:3d}] → {p.pid} llegó\n")
            self.log.see("end")
            self.root.after(1000, self.tick)     # espera a que caigan
            return

        # Seleccionar proceso si no hay ninguno ejecutando
        if self.current is None:
            self.current = self.select_next_process()

        if self.current is None:    # CPU ociosa
            self.log.insert("end", f"[t={self.time:3d}] CPU ociosa (IDLE)\n")
            self.animate_gantt(self.time, "#ccc", "IDLE")
            self.time += 1
        else:
            p = self.current
            self.log.insert("end", f"[t={self.time:3d}] Ejecutando {p.pid} (Pri={p.pri})\n")
            self.animate_gantt(self.time, p.color, p.pid)
            p.rem -= 1
            if p.rem == 0:   # terminó
                p.ct = self.time + 1
                p.tat = p.ct - p.at
                p.wt = p.tat - p.bt
                self.log.insert("end", f"[t={self.time+1:3d}] {p.pid} TERMINÓ → CT={p.ct} | TAT={p.tat} | WT={p.wt}\n")
                self.current = None
            self.time += 1

        self.log.see("end")

        # Auto-scroll del canvas
        if self.time > 12:
            self.canvas.xview_moveto((self.time * UNIT - 600) / 10000)

        # ¿Terminó todo?
        if all(p.rem == 0 for p in self.procs):
            self.root.after(800, self.finish_simulation)
        else:
            self.root.after(self.delay, self.tick)

    def animate_arrival(self, p, x):
        y = -60
        rect = self.canvas.create_rectangle(x-38, y-16, x+38, y+16, fill=p.color, outline="black", width=2)
        txt  = self.canvas.create_text(x, y, text=p.pid, font=("Arial",11,"bold"))
        line = self.canvas.create_line(x, y+20, x, 140, fill="#666", dash=(4,4))

        def fall():
            nonlocal y
            if y < 100:
                y += 12
                self.canvas.coords(rect, x-38, y-16, x+38, y+16)
                self.canvas.coords(txt, x, y)
                self.canvas.coords(line, x, y+20, x, 140)
                self.root.after(50, fall)
            else:
                self.canvas.delete(rect, txt)

        fall()

    def animate_gantt(self, t, color, text):
        x1 = 10 + t * UNIT
        fill = self.canvas.create_rectangle(x1, 140, x1, 200, fill=color)
        txt_item = self.canvas.create_text(x1 + UNIT//2, 170, text=text,
                                          font=("Arial",12,"bold"),
                                          fill="white" if text != "IDLE" else "black",
                                          state="hidden")
        frame = 0
        def grow():
            nonlocal frame
            frame += 1
            self.canvas.coords(fill, x1, 140, x1 + frame*UNIT//10, 200)
            if frame >= 10:
                self.canvas.itemconfigure(txt_item, state="normal")
            else:
                self.root.after(40, grow)
        grow()

    def finish_simulation(self):
        self.running = False
        self.btn_pause.config(state="disabled")
        self.log.insert("end", "\n" + "="*50 + "\n")
        self.log.insert("end", "     SIMULACIÓN TERMINADA\n")
        self.log.insert("end", "="*50 + "\n\n")

        tat_total = wt_total = 0
        for p in sorted(self.procs, key=lambda x: x.pid):
            self.result_tree.insert("", "end", values=(p.pid, p.at, p.bt, p.pri, p.ct, p.tat, p.wt))
            tat_total += p.tat
            wt_total += p.wt

        n = len(self.procs)
        self.log.insert("end", f"Promedio Turnaround Time (TAT) = {tat_total/n:.2f}\n")
        self.log.insert("end", f"Promedio Waiting Time     (WT) = {wt_total/n:.2f}\n")
        self.log.see("end")


if __name__ == "__main__":
    root = tk.Tk()
    app = App(root)
    root.mainloop()