 ```python

import tkinter as tk
from tkinter import ttk, messagebox
import random
import time

class PrioritySchedulerSimulator:
    def __init__(self, master):
        self.master = master
        master.title("Simulador de Prioridad - Gemini")
        master.geometry("1400x900")

        # SOLO UNA FUENTE DE VERDAD
        self.processes = {}
        self.next_pid = 1
        self.simulation_speed = tk.DoubleVar(value=300)
        
        # Estado de simulación
        self.current_time = 0
        self.simulation_running = False
        self.is_paused = False
        self.after_id = None
        self.ready_queue = []
        self.current_process = None
        self.simulation_results = {}
        self.total_processes_finished = 0

        # Configuración
        self._setup_styles()
        self._create_interface()

    def _setup_styles(self):
        self.style = ttk.Style()
        self.style.theme_use('clam')
        self.style.configure('TFrame', background='#f7f7f7')
        self.style.configure('TLabel', background='#f7f7f7', font=('Arial', 9))

    def _create_interface(self):
        # Frame principal
        self.left_frame = ttk.Frame(self.master, padding="5")
        self.left_frame.pack(side="left", fill="y")
        
        self.center_frame = ttk.Frame(self.master, padding="5")
        self.center_frame.pack(side="left", fill="both", expand=True)
        
        self.right_frame = ttk.Frame(self.master, padding="5")
        self.right_frame.pack(side="right", fill="both", expand=True)

        # Crear paneles iniciales
        self._create_input_panel(self.left_frame)
        self._create_control_panel(self.left_frame)
        self._create_legend_panel(self.left_frame)
        self._create_process_table(self.center_frame)
        self._create_log_panel(self.center_frame)
        self._create_results_table(self.center_frame)
        self._create_gantt_panel(self.right_frame)

    def _create_input_panel(self, parent):
        frame = ttk.LabelFrame(parent, text="Ingreso de Procesos", padding="8")
        frame.pack(fill="x", pady=5)

        ttk.Label(frame, text="AT (≥0):").grid(row=0, column=0, sticky="w", pady=2)
        self.at_entry = ttk.Entry(frame, width=8)
        self.at_entry.insert(0, "0")
        self.at_entry.grid(row=0, column=1, pady=2, padx=5)

        ttk.Label(frame, text="BT (≥1):").grid(row=1, column=0, sticky="w", pady=2)
        self.bt_entry = ttk.Entry(frame, width=8)
        self.bt_entry.insert(0, "5")
        self.bt_entry.grid(row=1, column=1, pady=2, padx=5)

        ttk.Label(frame, text="Prioridad (0-5):").grid(row=2, column=0, sticky="w", pady=2)
        self.priority_var = tk.StringVar(value="0")
        priority_combo = ttk.Combobox(frame, textvariable=self.priority_var, 
                                    values=[str(i) for i in range(6)], state="readonly", width=7)
        priority_combo.grid(row=2, column=1, pady=2, padx=5)

        ttk.Button(frame, text="Agregar Proceso", command=self.add_process).grid(row=3, column=0, columnspan=2, pady=8)

    def _create_control_panel(self, parent):
        frame = ttk.LabelFrame(parent, text="Controles", padding="8")
        frame.pack(fill="x", pady=5)

        btn_frame = ttk.Frame(frame)
        btn_frame.pack(fill="x", pady=5)
        
        self.start_btn = ttk.Button(btn_frame, text="Iniciar", command=self.start_simulation)
        self.start_btn.pack(side="left", expand=True, padx=2)
        
        self.pause_btn = ttk.Button(btn_frame, text="Pausar", command=self.pause_simulation, state="disabled")
        self.pause_btn.pack(side="left", expand=True, padx=2)
        
        self.reset_btn = ttk.Button(btn_frame, text="Reiniciar", command=self.reset_simulation, state="disabled")
        self.reset_btn.pack(side="left", expand=True, padx=2)

        mgmt_frame = ttk.Frame(frame)
        mgmt_frame.pack(fill="x", pady=5)
        
        ttk.Button(mgmt_frame, text="Eliminar", command=self.delete_process).pack(side="left", expand=True, padx=2)
        ttk.Button(mgmt_frame, text="Limpiar Todo", command=self.clear_all).pack(side="left", expand=True, padx=2)

        speed_frame = ttk.Frame(frame)
        speed_frame.pack(fill="x", pady=5)
        ttk.Label(speed_frame, text="Velocidad:").pack(side="left")
        ttk.Scale(speed_frame, from_=50, to=1000, orient="horizontal", 
                 variable=self.simulation_speed).pack(side="left", fill="x", expand=True, padx=5)

    def _create_legend_panel(self, parent):
        self.legend_frame = ttk.LabelFrame(parent, text="Leyenda de Procesos", padding="8")
        self.legend_frame.pack(fill="both", expand=True, pady=5)
        self.legend_content = ttk.Frame(self.legend_frame)
        self.legend_content.pack(fill="both", expand=True)
        self._update_legend()

    def _create_process_table(self, parent):
        frame = ttk.LabelFrame(parent, text="Procesos Ingresados", padding="8")
        frame.pack(fill="both", expand=True, pady=5)

        self.process_tree = ttk.Treeview(frame, columns=('PID', 'AT', 'BT', 'Priority'), show='headings', height=10)
        self.process_tree.pack(fill="both", expand=True)

        for col, text in [('PID', 'PID'), ('AT', 'AT'), ('BT', 'BT'), ('Priority', 'Prioridad')]:
            self.process_tree.heading(col, text=text)
            self.process_tree.column(col, width=60, anchor='center')

        # Llenar tabla con procesos actuales
        self._refresh_process_table()

    def _refresh_process_table(self):
        """Llena la tabla SOLO con los procesos actuales"""
        self.process_tree.delete(*self.process_tree.get_children())
        for pid, data in self.processes.items():
            self.process_tree.insert('', 'end', values=(
                pid, data['AT'], data['BT'], data['Priority']
            ))

    def _create_log_panel(self, parent):
        frame = ttk.LabelFrame(parent, text="Log de Eventos", padding="8")
        frame.pack(fill="both", expand=True, pady=5)

        self.log_text = tk.Text(frame, wrap='word', height=8, state='disabled', font=('Consolas', 8))
        self.log_text.pack(fill="both", expand=True)

        scrollbar = ttk.Scrollbar(frame, command=self.log_text.yview)
        scrollbar.pack(side="right", fill="y")
        self.log_text.config(yscrollcommand=scrollbar.set)

    def _create_results_table(self, parent):
        frame = ttk.LabelFrame(parent, text="Resultados Finales", padding="8")
        frame.pack(fill="x", pady=5)

        self.results_tree = ttk.Treeview(frame, columns=('PID', 'AT', 'BT', 'CT', 'TAT', 'WT'), show='headings', height=6)
        self.results_tree.pack(fill="x")

        for col, text in [('PID', 'PID'), ('AT', 'AT'), ('BT', 'BT'), ('CT', 'CT'), ('TAT', 'TAT'), ('WT', 'WT')]:
            self.results_tree.heading(col, text=text)
            self.results_tree.column(col, width=50, anchor='center')

        stats_frame = ttk.Frame(frame)
        stats_frame.pack(fill="x", pady=5)
        self.avg_tat_label = ttk.Label(stats_frame, text="Promedio TAT: N/A")
        self.avg_tat_label.pack(side="left", padx=10)
        self.avg_wt_label = ttk.Label(stats_frame, text="Promedio WT: N/A")
        self.avg_wt_label.pack(side="left", padx=10)

    def _create_gantt_panel(self, parent):
        frame = ttk.LabelFrame(parent, text="Diagrama de Gantt", padding="8")
        frame.pack(fill="both", expand=True, pady=5)

        canvas_frame = ttk.Frame(frame)
        canvas_frame.pack(fill="both", expand=True)

        self.gantt_canvas = tk.Canvas(canvas_frame, bg='white', height=300)
        self.gantt_canvas.pack(side="left", fill="both", expand=True)

        v_scroll = ttk.Scrollbar(canvas_frame, orient="vertical", command=self.gantt_canvas.yview)
        v_scroll.pack(side="right", fill="y")
        self.gantt_canvas.configure(yscrollcommand=v_scroll.set)

        h_scroll = ttk.Scrollbar(frame, orient="horizontal", command=self.gantt_canvas.xview)
        h_scroll.pack(side="bottom", fill="x")
        self.gantt_canvas.configure(xscrollcommand=h_scroll.set)

        self.unit_width = 40
        self.row_height = 35

    def generate_color(self):
        return f'#{random.randint(0x60, 0xFF):02X}{random.randint(0x60, 0xFF):02X}{random.randint(0x60, 0xFF):02X}'

    def add_process(self):
        if self.simulation_running:
            messagebox.showwarning("Error", "No se pueden agregar procesos durante la simulación")
            return

        try:
            at = int(self.at_entry.get())
            bt = int(self.bt_entry.get())
            priority = int(self.priority_var.get())
            
            if at < 0 or bt < 1 or not 0 <= priority <= 5:
                raise ValueError
                
        except ValueError:
            messagebox.showerror("Error", "Datos inválidos. AT≥0, BT≥1, Prioridad 0-5")
            return

        pid = f"P{self.next_pid}"
        color = self.generate_color()
        
        # Agregar proceso
        self.processes[pid] = {
            'AT': at, 'BT': bt, 'OriginalBT': bt, 
            'Priority': priority, 'Color': color, 'Start': -1
        }

        # Actualizar interfaz
        self._refresh_process_table()
        self._update_legend()
        self.log_event(f"➕ Proceso {pid} agregado")
        
        self.next_pid += 1

    def delete_process(self):
        if self.simulation_running:
            messagebox.showwarning("Error", "No se pueden eliminar procesos durante la simulación")
            return

        selection = self.process_tree.selection()
        if not selection:
            messagebox.showwarning("Advertencia", "Selecciona un proceso para eliminar")
            return

        # ✅ CORRECCIÓN: Obtener el PID del item seleccionado
        item = selection[0]
        values = self.process_tree.item(item, 'values')
        
        if not values:
            messagebox.showerror("Error", "No se pudo obtener el PID del proceso")
            return
            
        pid = values[0]  # El PID está en la primera columna
        
        print(f"🔴 ELIMINANDO PROCESO: {pid}")
        print(f"🔴 Procesos ANTES de eliminar: {list(self.processes.keys())}")
        
        # Verificar que el proceso existe
        if pid not in self.processes:
            messagebox.showerror("Error", f"El proceso {pid} no existe")
            return
        
        # ELIMINACIÓN COMPLETA
        del self.processes[pid]
        print(f"✅ Eliminado de processes: {pid}")
        print(f"🟢 Procesos DESPUÉS de eliminar: {list(self.processes.keys())}")
        
        # Limpiar cualquier rastro en otras estructuras
        self.simulation_results.pop(pid, None)
        if pid in self.ready_queue:
            self.ready_queue.remove(pid)
        if self.current_process == pid:
            self.current_process = None

        # ACTUALIZACIÓN INMEDIATA DE LA INTERFAZ
        self._refresh_interface_after_deletion(pid)

    def _refresh_interface_after_deletion(self, deleted_pid):
        """Actualiza la interfaz después de eliminar un proceso"""
        print(f"🔄 Actualizando interfaz. Procesos restantes: {list(self.processes.keys())}")
        
        # 1. Actualizar tabla de procesos
        self._refresh_process_table()
        
        # 2. Actualizar leyenda
        self._update_legend()
        
        # 3. Limpiar resultados del proceso eliminado
        self._clear_results_for_process(deleted_pid)
        
        # 4. Limpiar Gantt
        self.gantt_canvas.delete("all")
        
        # 5. Actualizar log
        self.log_event(f"❌ Proceso {deleted_pid} eliminado")
        self.log_event(f"📊 Procesos restantes: {len(self.processes)}")

    def _clear_results_for_process(self, pid):
        """Elimina un proceso específico de la tabla de resultados"""
        items_to_delete = []
        for item in self.results_tree.get_children():
            values = self.results_tree.item(item, 'values')
            if values and values[0] == pid:
                items_to_delete.append(item)
        
        for item in items_to_delete:
            self.results_tree.delete(item)
        
        # Actualizar promedios
        self._update_averages()

    def _update_legend(self):
        """Actualiza SOLO la leyenda"""
        if hasattr(self, 'legend_content'):
            for widget in self.legend_content.winfo_children():
                widget.destroy()

            if not self.processes:
                ttk.Label(self.legend_content, text="No hay procesos", foreground="gray").pack(pady=10)
                return

            for pid, data in self.processes.items():
                frame = ttk.Frame(self.legend_content)
                frame.pack(fill="x", pady=2)
                
                color_box = tk.Label(frame, bg=data['Color'], width=4, height=1, relief="sunken")
                color_box.pack(side="left", padx=5)
                
                label_text = f"{pid} (P:{data['Priority']})"
                ttk.Label(frame, text=label_text, font=('Arial', 9)).pack(side="left")

    def _update_averages(self):
        total_tat = total_wt = 0
        count = 0
        
        for item in self.results_tree.get_children():
            values = self.results_tree.item(item, 'values')
            if len(values) >= 6:
                try:
                    tat = float(values[4]) if values[4] != 'N/A' else 0
                    wt = float(values[5]) if values[5] != 'N/A' else 0
                    total_tat += tat
                    total_wt += wt
                    count += 1
                except (ValueError, IndexError):
                    continue
        
        if count > 0:
            self.avg_tat_label.config(text=f"Promedio TAT: {total_tat/count:.2f}")
            self.avg_wt_label.config(text=f"Promedio WT: {total_wt/count:.2f}")
        else:
            self.avg_tat_label.config(text="Promedio TAT: N/A")
            self.avg_wt_label.config(text="Promedio WT: N/A")

    def clear_all(self):
        if self.simulation_running:
            messagebox.showwarning("Error", "Debe reiniciar la simulación primero")
            return
        
        # Limpiar todo
        self.processes.clear()
        self.simulation_results.clear()
        self.ready_queue.clear()
        self.next_pid = 1
        self.current_process = None
        self.total_processes_finished = 0
        self.current_time = 0
        
        # Actualizar interfaz
        self._refresh_process_table()
        self._update_legend()
        self.results_tree.delete(*self.results_tree.get_children())
        self.gantt_canvas.delete("all")
        self.avg_tat_label.config(text="Promedio TAT: N/A")
        self.avg_wt_label.config(text="Promedio WT: N/A")
        
        self.log_text.config(state='normal')
        self.log_text.delete('1.0', tk.END)
        self.log_text.config(state='disabled')
        
        self.log_event("🧹 Sistema completamente limpiado")

    def log_event(self, message):
        if hasattr(self, 'log_text'):
            self.log_text.config(state='normal')
            self.log_text.insert('end', f"t={self.current_time}: {message}\n")
            self.log_text.see('end')
            self.log_text.config(state='disabled')

    def start_simulation(self):
        if not self.processes:
            messagebox.showwarning("Error", "Agrega procesos primero")
            return

        # Reiniciar estado de simulación
        self.current_time = 0
        self.ready_queue = []
        self.current_process = None
        self.simulation_results = {}
        self.total_processes_finished = 0
        self.simulation_running = True

        # Resetear procesos
        for pid in self.processes:
            self.processes[pid]['BT'] = self.processes[pid]['OriginalBT']
            self.processes[pid]['Start'] = -1

        # Limpiar UI
        self.results_tree.delete(*self.results_tree.get_children())
        self.gantt_canvas.delete("all")
        self.avg_tat_label.config(text="Promedio TAT: N/A")
        self.avg_wt_label.config(text="Promedio WT: N/A")
        
        self.log_text.config(state='normal')
        self.log_text.delete('1.0', tk.END)
        self.log_text.config(state='disabled')

        # Configurar botones
        self.start_btn.config(state="disabled")
        self.pause_btn.config(state="normal")
        self.reset_btn.config(state="normal")

        self.log_event("🚀 SIMULACIÓN INICIADA")
        self.log_event(f"Procesos: {', '.join(self.processes.keys())}")
        self._draw_initial_gantt()
        self.simulation_step()

    def _draw_initial_gantt(self):
        self.gantt_canvas.delete("all")
        
        self.gantt_canvas.create_line(0, 250, 2000, 250, fill="gray", width=2)
        
        processes_sorted = sorted(self.processes.items(), key=lambda x: (x[1]['AT'], x[0]))
        
        for i, (pid, data) in enumerate(processes_sorted):
            at = data['AT']
            color = data['Color']
            x_coord = at * self.unit_width
            y_row = 30 + (i * self.row_height)
            
            self.gantt_canvas.create_line(x_coord, 250, x_coord, y_row, 
                                        dash=(2, 2), fill=color, width=2)
            self.gantt_canvas.create_oval(x_coord - 4, 246, x_coord + 4, 254, fill=color)
            self.gantt_canvas.create_text(x_coord + 8, y_row - 15, anchor="w", 
                                        text=pid, fill=color, font=('Arial', 10, 'bold'))
        
        max_at = max(data['AT'] for data in self.processes.values()) if self.processes else 10
        for t in range(0, max_at + 20, 5):
            x = t * self.unit_width
            self.gantt_canvas.create_line(x, 245, x, 255, fill="black")
            self.gantt_canvas.create_text(x, 265, text=str(t), font=('Arial', 9))

    def simulation_step(self):
        if not self.simulation_running or self.is_paused:
            return

        if self.total_processes_finished >= len(self.processes):
            self.finish_simulation()
            return

        # Procesar llegadas
        arrivals = [pid for pid, data in self.processes.items() 
                   if data['AT'] == self.current_time and data['BT'] > 0]
        for pid in arrivals:
            self.ready_queue.append(pid)
            self.log_event(f"➡️ {pid} llegó")

        # Planificación
        if self.current_process is None and self.ready_queue:
            self.ready_queue.sort(key=lambda pid: (
                self.processes[pid]['Priority'], 
                self.processes[pid]['AT']
            ))
            self.current_process = self.ready_queue.pop(0)
            
            if self.processes[self.current_process]['Start'] == -1:
                self.processes[self.current_process]['Start'] = self.current_time
            self.log_event(f"🏃 {self.current_process} ejecutando")

        # Ejecución
        if self.current_process and self.current_process in self.processes:
            pid = self.current_process
            self.processes[pid]['BT'] -= 1
            
            self._update_gantt_display()
            
            if self.processes[pid]['BT'] <= 0:
                self._finalize_process(pid)
                self.current_process = None

        self.current_time += 1
        self.after_id = self.master.after(int(self.simulation_speed.get()), self.simulation_step)

    def _update_gantt_display(self):
        if not self.current_process:
            return

        pid = self.current_process
        color = self.processes[pid]['Color']
        start_time = self.processes[pid]['Start']
        
        x0 = start_time * self.unit_width
        x1 = (self.current_time + 1) * self.unit_width
        
        processes_sorted = sorted(self.processes.items(), key=lambda x: (x[1]['AT'], x[0]))
        row = 0
        for i, (process_pid, _) in enumerate(processes_sorted):
            if process_pid == pid:
                row = i
                break
        
        y0 = 30 + (row * self.row_height)
        y1 = y0 + 25

        self.gantt_canvas.delete(f"current_{pid}")
        
        if x1 - x0 < self.unit_width * 0.5:
            x1_visual = x0 + self.unit_width * 0.8
        else:
            x1_visual = x1
            
        self.gantt_canvas.create_rectangle(x0, y0, x1_visual, y1, 
                                         fill=color, outline='black', width=2,
                                         tags=f"current_{pid}")
        
        self.gantt_canvas.create_text((x0 + x1_visual) / 2, (y0 + y1) / 2, 
                                    text=pid, fill='black', font=('Arial', 9, 'bold'),
                                    tags=f"current_{pid}")

        current_x = (self.current_time + 1) * self.unit_width
        self.gantt_canvas.delete("current_time")
        self.gantt_canvas.create_line(current_x, 20, current_x, 270, 
                                    fill="red", width=2, tags="current_time")

        self.gantt_canvas.xview_moveto(min(1.0, (self.current_time * self.unit_width) / 5000))

    def _finalize_process(self, pid):
        if pid not in self.processes:
            return
            
        data = self.processes[pid]
        ct = self.current_time + 1
        tat = ct - data['AT']
        wt = max(0, tat - data['OriginalBT'])

        self.simulation_results[pid] = {'CT': ct, 'TAT': tat, 'WT': wt}
        self.total_processes_finished += 1
        
        self.log_event(f"✅ {pid} terminó")

    def pause_simulation(self):
        if self.is_paused:
            self.is_paused = False
            self.pause_btn.config(text="Pausar")
            self.log_event("▶️ Reanudada")
            self.simulation_step()
        else:
            self.is_paused = True
            self.pause_btn.config(text="Reanudar")
            self.log_event("⏸️ Pausada")
            if self.after_id:
                self.master.after_cancel(self.after_id)

    def reset_simulation(self):
        if self.after_id:
            self.master.after_cancel(self.after_id)
            
        self.simulation_running = False
        self.is_paused = False
        
        # Resetear variables de simulación
        self.current_time = 0
        self.ready_queue = []
        self.current_process = None
        self.simulation_results = {}
        self.total_processes_finished = 0
        
        # Resetear BT de todos los procesos
        for pid in self.processes:
            self.processes[pid]['BT'] = self.processes[pid]['OriginalBT']
            self.processes[pid]['Start'] = -1
        
        # Limpiar interfaz
        self.results_tree.delete(*self.results_tree.get_children())
        self.gantt_canvas.delete("all")
        self.avg_tat_label.config(text="Promedio TAT: N/A")
        self.avg_wt_label.config(text="Promedio WT: N/A")
        
        # Limpiar log de eventos
        self.log_text.config(state='normal')
        self.log_text.delete('1.0', tk.END)
        self.log_text.config(state='disabled')
        
        # Actualizar botones
        self.start_btn.config(state="normal")
        self.pause_btn.config(state="disabled", text="Pausar")
        self.reset_btn.config(state="disabled")
        
        self.log_event("🔄 Simulación reiniciada - Todo limpio")

    def finish_simulation(self):
        if self.after_id:
            self.master.after_cancel(self.after_id)
            
        self.simulation_running = False
        self.start_btn.config(state="normal")
        self.pause_btn.config(state="disabled")
        
        # Mostrar resultados
        self.results_tree.delete(*self.results_tree.get_children())
        
        total_tat = total_wt = 0
        count = 0
        
        for pid, data in self.processes.items():
            if pid in self.simulation_results:
                results = self.simulation_results[pid]
                ct = results.get('CT', 'N/A')
                tat = results.get('TAT', 'N/A')
                wt = results.get('WT', 'N/A')
                
                self.results_tree.insert('', 'end', values=(
                    pid, data['AT'], data['OriginalBT'], ct, tat, wt
                ))
                
                if isinstance(tat, (int, float)) and isinstance(wt, (int, float)):
                    total_tat += tat
                    total_wt += wt
                    count += 1

        if count > 0:
            self.avg_tat_label.config(text=f"Promedio TAT: {total_tat/count:.2f}")
            self.avg_wt_label.config(text=f"Promedio WT: {total_wt/count:.2f}")
        
        self.log_event("🏁 SIMULACIÓN FINALIZADA")

if __name__ == '__main__':
    root = tk.Tk()
    app = PrioritySchedulerSimulator(root)
    root.mainloop()