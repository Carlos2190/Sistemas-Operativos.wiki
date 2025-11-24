 ```python

import tkinter as tk
from tkinter import ttk, messagebox, scrolledtext
import copy 

# --- CONSTANTES DE COLOR ---
COLOR_FONDO_LIENZO = "#F0F0F0"
COLOR_EJECUTANDO = "#4CAF50"  # Verde brillante (E - actual)
COLOR_FINALIZADO = "#2E7D32" # Verde oscuro (E - terminado)
COLOR_ESPERA = "#FF9800"      # Naranja (P)
COLOR_NO_LLEGADO = "#E0E0E0"  # Gris claro (N)
COLOR_TEXTO_CLARO = "#FFFFFF"
COLOR_LINEA_TIEMPO = "#C62828" # Rojo

# --- CLASE PROCESO ---
class Proceso:
    def __init__(self, id_proceso, t_llegada, t_ejecucion):
        self.id = str(id_proceso)
        self.t_llegada = int(t_llegada)
        self.t_ejecucion = int(t_ejecucion)
        self.inicio = -1    
        self.fin = -1       
        self.t_espera = 0
        self.t_sistema = 0

    def get_id(self): return self.id
    def get_llegada(self): return self.t_llegada
    def get_ejecucion(self): return self.t_ejecucion
    def get_inicio(self): return self.inicio
    def get_fin(self): return self.fin
    def get_espera(self): return self.t_espera
    def get_sistema(self): return self.t_sistema

    def set_inicio(self, valor):
        self.inicio = valor
        self.calcular_tiempos()

    def set_fin(self, valor):
        self.fin = valor
        self.calcular_tiempos()
        
    def calcular_tiempos(self):
        if self.inicio != -1:
            self.t_espera = max(0, self.inicio - self.t_llegada)
        if self.fin != -1:
            self.t_sistema = max(0, self.fin - self.t_llegada)

# --- CLASE PLANIFICADOR SJF ---
class PlanificadorSJF:
    def __init__(self, procesos):
        # Orden original de ingreso para SJF no expulsion
        self.procesos_entrada = procesos
        self.tiempo_actual = 0
        self.ready_queue = []
        self.secuencia_ejecucion = {}

    def _seleccionar_siguiente(self):
        if not self.ready_queue:
            return None
        siguiente = min(self.ready_queue, key=lambda p: p.get_ejecucion())
        self.ready_queue.remove(siguiente)
        return siguiente

    def ejecutar(self):
        procs_pendientes = list(self.procesos_entrada)
        self.tiempo_actual = 0
        self.ejecucion_final = []
        self.ready_queue = []
        self.secuencia_ejecucion = {}

        while procs_pendientes or self.ready_queue:
            i = 0
            while i < len(procs_pendientes):
                p = procs_pendientes[i]
                if p.t_llegada <= self.tiempo_actual:
                    self.ready_queue.append(p)
                    procs_pendientes.pop(i)
                else:
                    i += 1

            if self.ready_queue:
                p_actual = self._seleccionar_siguiente()
                if self.tiempo_actual < p_actual.t_llegada:
                    self.tiempo_actual = p_actual.t_llegada

                if p_actual.get_inicio() == -1:
                    p_actual.set_inicio(self.tiempo_actual)

                t_inicio_seg = self.tiempo_actual
                t_fin = self.tiempo_actual + p_actual.t_ejecucion
                p_actual.set_fin(t_fin)
                self.tiempo_actual = t_fin
                t_fin_seg = self.tiempo_actual

                pid = p_actual.get_id()
                if pid not in self.secuencia_ejecucion:
                    self.secuencia_ejecucion[pid] = []
                self.secuencia_ejecucion[pid].append((t_inicio_seg, t_fin_seg))

                if p_actual not in self.ejecucion_final:
                    self.ejecucion_final.append(p_actual)

            elif procs_pendientes:
                procs_pendientes.sort(key=lambda p: p.t_llegada)
                self.tiempo_actual = procs_pendientes[0].t_llegada
            else:
                break

        return self.ejecucion_final, self.secuencia_ejecucion

# --- CLASE PRINCIPAL DE LA APLICACIÓN ---
class AppSJF(tk.Tk):
    def __init__(self):
        super().__init__()
        self.title("Simulador SJF No Expulsivo (Animado)")
        self.geometry("1100x750")
        self.configure(bg="#f4f7f6")
        
        self.procesos_ingresados_orden = []
        self.procesos_ingresados_map = {}
        self.last_execution_results = []
        self.secuencia_ejecucion = {}
        self.tiempo_final_simulacion = 0
        self.tiempo_actual_animacion = 0
        self.esta_animando = False
        self.animacion_handler = None
        self.delay_ms = 1000

        self.setup_styles()
        self.create_widgets()
        self.cargar_valores_defecto()

    def setup_styles(self):
        style = ttk.Style(self)
        style.theme_use('clam')
        style.configure("TFrame", background="#ffffff")
        style.configure("TEntry", fieldbackground="#f0f0f0")
        style.configure("TButton", font=("Segoe UI", 10, "bold"), padding=10)
        style.configure("Control.TButton", background="#007bff", foreground="#ffffff")
        style.map("Control.TButton", background=[('active', '#0056b3')])
        style.configure("Danger.TButton", background="#dc3545", foreground="#ffffff")
        style.map("Danger.TButton", background=[('active', '#c82333')])
        style.configure("Execute.TButton", background="#28a745", foreground="#ffffff")
        style.map("Execute.TButton", background=[('active', '#1e7e34')])
        style.configure("Treeview.Heading", font=("Segoe UI", 10, "bold"))
        style.configure("Treeview", font=("Segoe UI", 9), rowheight=25)
        style.map('Treeview', background=[('selected', '#a0c8f5')])
        style.configure("TLabel", background="#ffffff", font=("Segoe UI", 10))
        style.configure("Title.TLabel", background="#f4f7f6", font=("Segoe UI", 14, "bold"))
        style.configure("Subtitle.TLabel", background="#ffffff", font=("Segoe UI", 12, "bold"))

    def create_widgets(self):
        main_container = ttk.Frame(self, padding="15", style="TFrame")
        main_container.pack(fill="both", expand=True)
        main_container.grid_columnconfigure(0, weight=1)
        main_container.grid_columnconfigure(1, weight=3)
        main_container.grid_rowconfigure(0, weight=1)

        left_panel = ttk.Frame(main_container, padding="15", relief="solid", borderwidth=1)
        left_panel.grid(row=0, column=0, sticky="nsew", padx=10, pady=10)
        left_panel.grid_rowconfigure(2, weight=1)
        
        ttk.Label(left_panel, text="⚙️ Panel de Control", style="Title.TLabel").pack(fill='x', pady=(0, 15))

        input_frame = ttk.Frame(left_panel, padding=10, style="TFrame")
        input_frame.pack(fill='x', pady=5, padx=5)
        ttk.Label(input_frame, text="**Ingresar Nuevo Proceso**", style="Subtitle.TLabel").grid(row=0, column=0, columnspan=2, pady=(0, 10), sticky='w')

        self.id_var = tk.StringVar(value="P1")
        self.llegada_var = tk.StringVar(value="0")
        self.rafaga_var = tk.StringVar(value="5")

        fields = [("ID", self.id_var), ("Llegada (t_llegada)", self.llegada_var), ("Ráfaga (t_ejecucion)", self.rafaga_var)]
        for i, (label_text, var) in enumerate(fields):
            ttk.Label(input_frame, text=label_text + ":", width=18).grid(row=i + 1, column=0, pady=5, sticky='w')
            ttk.Entry(input_frame, textvariable=var, width=15).grid(row=i + 1, column=1, pady=5, sticky='ew')
            input_frame.grid_columnconfigure(1, weight=1)
            
        ttk.Button(input_frame, text="➕ Agregar Proceso", command=self.agregar_proceso, style="Control.TButton").grid(row=4, column=0, columnspan=2, pady=(15, 5), sticky='ew')

        ttk.Label(left_panel, text="\n📋 Lista de Procesos Ingresados", style="Subtitle.TLabel").pack(fill='x', pady=(10, 5))
        table_frame = ttk.Frame(left_panel, style="TFrame")
        table_frame.pack(fill="both", expand=True)
        
        self.tree = ttk.Treeview(table_frame, columns=("Llegada", "Rafaga"), show="headings", selectmode="extended")
        self.tree.heading("#0", text="ID")
        self.tree.heading("Llegada", text="T. Llegada")
        self.tree.heading("Rafaga", text="T. Ráfaga")
        self.tree.column("#0", width=50, stretch=tk.NO, anchor='center')
        self.tree.column("Llegada", width=100, anchor='center')
        self.tree.column("Rafaga", width=100, anchor='center')
        vsb = ttk.Scrollbar(table_frame, orient="vertical", command=self.tree.yview)
        self.tree.configure(yscrollcommand=vsb.set)
        self.tree.grid(row=0, column=0, sticky='nsew')
        vsb.grid(row=0, column=1, sticky='ns')
        table_frame.grid_columnconfigure(0, weight=1)
        table_frame.grid_rowconfigure(0, weight=1)
        self.tree.bind('<Delete>', self.eliminar_proceso)

        control_frame = ttk.Frame(left_panel, style="TFrame")
        control_frame.pack(fill='x', pady=(15, 0))
        ttk.Button(control_frame, text="🗑️ Eliminar Seleccionado", command=lambda: self.eliminar_proceso(None), style="Danger.TButton").pack(fill='x', pady=5)
        
        exec_frame = ttk.Frame(control_frame, style="TFrame")
        exec_frame.pack(fill='x', pady=5)
        ttk.Button(exec_frame, text="🚀 F5: Ejecutar Completo", command=self.ejecutar_completo, style="Execute.TButton").pack(side='left', fill='x', expand=True, padx=(0, 5))
        self.btn_animar = ttk.Button(exec_frame, text="▶️ F6: Iniciar Animación", command=self.iniciar_animacion, style="Execute.TButton")
        self.btn_animar.pack(side='left', fill='x', expand=True)

        reset_frame = ttk.Frame(control_frame, style="TFrame")
        reset_frame.pack(fill='x', pady=5)
        self.btn_pausa = ttk.Button(reset_frame, text="⏸️ Pausar", command=self.pausar_animacion, style="Control.TButton", state=tk.DISABLED)
        self.btn_pausa.pack(side='left', fill='x', expand=True, padx=(0, 5))
        ttk.Button(reset_frame, text="🧹 Limpiar Todo", command=self.limpiar_todo, style="Danger.TButton").pack(side='left', fill='x', expand=True, padx=5)
        ttk.Button(reset_frame, text="🔄 Valores por Defecto", command=self.cargar_valores_defecto, style="Control.TButton").pack(side='left', fill='x', expand=True)

        right_panel = ttk.Frame(main_container, padding="15", relief="solid", borderwidth=1)
        right_panel.grid(row=0, column=1, sticky="nsew", padx=10, pady=10)
        right_panel.grid_rowconfigure(1, weight=1)
        right_panel.grid_rowconfigure(3, weight=1)
        
        ttk.Label(right_panel, text="📊 Diagrama de Gantt", style="Title.TLabel").grid(row=0, column=0, sticky='w', pady=(0, 5))
        self.gantt_frame = ttk.Frame(right_panel)
        self.gantt_frame.grid(row=1, column=0, sticky="nsew", pady=(0, 10))
        self.gantt_canvas = tk.Canvas(self.gantt_frame, bg=COLOR_FONDO_LIENZO, height=200, relief="flat", highlightthickness=1)
        self.gantt_canvas.pack(fill='both', expand=True)
        self.gantt_canvas.bind('<Configure>', self.handle_gantt_resize)

        ttk.Label(right_panel, text="📝 Métricas de Ejecución", style="Title.TLabel").grid(row=2, column=0, sticky='w', pady=(10, 5))
        self.resultados_text = scrolledtext.ScrolledText(right_panel, height=10, font=("Consolas", 10), bg="#e9ecef")
        self.resultados_text.grid(row=3, column=0, sticky="nsew")
        
        self.bind('<F5>', lambda event: self.ejecutar_completo())
        self.bind('<F6>', lambda event: self.iniciar_animacion())

    # --- LÓGICA DE PROCESOS ---
    def cargar_valores_defecto(self):
        self.limpiar_todo()
        procesos_defecto = [("A", 0, 3), ("B", 2, 4), ("C", 3, 5), ("D", 6, 7), ("E", 4, 3)]
        for id_proc, t_llegada, t_ejecucion in procesos_defecto:
            p = Proceso(id_proc, t_llegada, t_ejecucion)
            self.procesos_ingresados_map[id_proc] = p
            self.procesos_ingresados_orden.append(p)
            self.tree.insert("", tk.END, iid=id_proc, text=id_proc, values=(t_llegada, t_ejecucion))
        self.id_var.set("F"); self.llegada_var.set("0"); self.rafaga_var.set("5")
        messagebox.showinfo("Procesos Cargados", "Se han cargado los procesos A, B, C, D y E.")
        
    def limpiar_todo(self):
        self.pausar_animacion()
        self.procesos_ingresados_orden = []
        self.procesos_ingresados_map = {}
        self.tree.delete(*self.tree.get_children())
        self.limpiar_resultados()
        
    def agregar_proceso(self):
        id_proc = self.id_var.get().strip()
        try:
            t_llegada = int(self.llegada_var.get().strip())
            t_ejecucion = int(self.rafaga_var.get().strip())
            if t_llegada < 0 or t_ejecucion <= 0:
                raise ValueError()
        except ValueError:
            messagebox.showerror("Error de Entrada", "Valores numéricos inválidos")
            return
        if not id_proc or id_proc in self.procesos_ingresados_map:
            messagebox.showwarning("Error", f"ID '{id_proc}' inválido o duplicado")
            return
        p = Proceso(id_proc, t_llegada, t_ejecucion)
        self.procesos_ingresados_map[id_proc] = p
        self.procesos_ingresados_orden.append(p)
        self.tree.insert("", tk.END, iid=id_proc, text=id_proc, values=(t_llegada, t_ejecucion))
        self.limpiar_resultados()

    def eliminar_proceso(self, event):
        seleccion = self.tree.selection()
        if not seleccion: return
        if messagebox.askyesno("Confirmar", f"Eliminar {len(seleccion)} proceso(s)?"):
            for item in seleccion:
                pid = self.tree.item(item, "text")
                self.tree.delete(item)
                if pid in self.procesos_ingresados_map:
                    del self.procesos_ingresados_map[pid]
                    self.procesos_ingresados_orden = [p for p in self.procesos_ingresados_orden if p.id != pid]
            self.limpiar_resultados()

    def limpiar_resultados(self):
        self.pausar_animacion()
        self.tiempo_actual_animacion = 0
        self.last_execution_results = []
        self.secuencia_ejecucion = {}
        self.tiempo_final_simulacion = 0
        self.gantt_canvas.delete("all")
        self.resultados_text.delete(1.0, tk.END)
        self.btn_animar.config(text="▶️ F6: Iniciar Animación", state=tk.NORMAL)
        self.btn_pausa.config(text="⏸️ Pausar", state=tk.DISABLED)

    # --- EJECUCIÓN ---
    def _pre_ejecucion(self):
        if not self.procesos_ingresados_map: 
            messagebox.showwarning("Advertencia", "No hay procesos")
            return False
        self.limpiar_resultados()
        procesos_a_simular = [Proceso(p.id, p.t_llegada, p.t_ejecucion) for p in self.procesos_ingresados_orden]
        planificador = PlanificadorSJF(procesos_a_simular)
        results, seq = planificador.ejecutar()
        self.last_execution_results = results
        self.secuencia_ejecucion = seq
        self.tiempo_final_simulacion = planificador.tiempo_actual
        return True

    def ejecutar_completo(self):
        self.pausar_animacion()
        if self._pre_ejecucion():
            self.tiempo_actual_animacion = self.tiempo_final_simulacion
            self.mostrar_resultados(self.last_execution_results)
            self._force_gantt_draw()

    def iniciar_animacion(self):
        if self.esta_animando: return
        if not self.last_execution_results and not self._pre_ejecucion(): return
        if self.tiempo_actual_animacion >= self.tiempo_final_simulacion:
            self.tiempo_actual_animacion = 0
        self.esta_animando = True
        self.btn_animar.config(text="... Animando ...", state=tk.DISABLED)
        self.btn_pausa.config(text="⏸️ Pausar", state=tk.NORMAL)
        self.avanzar_tick()

    def pausar_animacion(self):
        if self.animacion_handler:
            self.after_cancel(self.animacion_handler)
            self.animacion_handler = None
        self.esta_animando = False
        self.btn_animar.config(text="▶️ F6: Reanudar Animación", state=tk.NORMAL)
        self.btn_pausa.config(text="▶️ Reanudar", state=tk.NORMAL)

    def avanzar_tick(self):
        if not self.esta_animando or self.tiempo_actual_animacion >= self.tiempo_final_simulacion:
            self.pausar_animacion()
            self.tiempo_actual_animacion = self.tiempo_final_simulacion
            self._force_gantt_draw()
            self.mostrar_resultados(self.last_execution_results)
            self.btn_animar.config(text="✅ Animación Terminada", state=tk.DISABLED)
            return
        self.tiempo_actual_animacion += 1
        self._force_gantt_draw()
        self.animacion_handler = self.after(self.delay_ms, self.avanzar_tick)

    def _force_gantt_draw(self):
        if not self.last_execution_results: return
        self.gantt_canvas.update_idletasks()
        w = self.gantt_canvas.winfo_width()
        if w > 100:
            self.generar_gantt(w, self.tiempo_actual_animacion)
        else:
            self.after(100, self._force_gantt_draw)

    def handle_gantt_resize(self, event):
        if self.last_execution_results and event.width > 10:
            self.generar_gantt(event.width, self.tiempo_actual_animacion)

    # --- DIBUJADO DE GANTT ---
    def generar_gantt(self, w, t_actual):
        self.gantt_canvas.delete("all")
        if not self.last_execution_results or w <= 100: return
        max_t = self.tiempo_final_simulacion
        C_H, PADDING_H, MIN_W = 40, 10, 20
        canvas_h = (len(self.procesos_ingresados_orden) * (C_H + PADDING_H)) + 40
        self.gantt_canvas.config(height=canvas_h)
        inicio_x = 40
        area_total = w - inicio_x - 10
        C_W = max(MIN_W, area_total / (max_t if max_t>0 else 1))
        y_offset = 20
        res_map = {p.get_id(): p for p in self.last_execution_results}
        for i, p in enumerate(self.procesos_ingresados_orden):
            p_id = p.get_id()
            y0 = y_offset + i*(C_H+PADDING_H)
            self.gantt_canvas.create_text(10, y0+C_H/2, text=p_id, anchor='w', font=("Segoe UI",10,"bold"), fill="#333")
            p_res = res_map.get(p_id)
            if not p_res: continue
            t_l, t_ini, t_fin = p_res.get_llegada(), p_res.get_inicio(), p_res.get_fin()
            # NO LLEGADO
            if min(t_l, t_actual) > 0:
                x0, x1 = inicio_x, inicio_x + min(t_l,t_actual)*C_W
                self.gantt_canvas.create_rectangle(x0,y0,x1,y0+C_H,fill=COLOR_NO_LLEGADO,outline="#C0C0C0")
            # ESPERA
            if min(t_ini,t_actual)-t_l>0:
                x0, x1 = inicio_x+t_l*C_W, inicio_x+min(t_ini,t_actual)*C_W
                self.gantt_canvas.create_rectangle(x0,y0,x1,y0+C_H,fill=COLOR_ESPERA,outline="#D35400")
            # EJECUCION
            for seg_inicio, seg_fin in self.secuencia_ejecucion.get(p_id,[]):
                if seg_fin <= t_actual:
                    x0, x1 = inicio_x+seg_inicio*C_W, inicio_x+seg_fin*C_W
                    color = COLOR_FINALIZADO
                elif seg_inicio<=t_actual<seg_fin:
                    x0, x1 = inicio_x+seg_inicio*C_W, inicio_x+t_actual*C_W
                    color = COLOR_EJECUTANDO
                else: continue
                self.gantt_canvas.create_rectangle(x0,y0,x1,y0+C_H,fill=color,outline="#388E3C")
        # ESCALA Y LINEA ROJA
        y_final = y_offset + len(self.procesos_ingresados_orden)*(C_H+PADDING_H)-PADDING_H
        for t in range(max_t+1):
            x = inicio_x + t*C_W
            self.gantt_canvas.create_line(x,y_offset-15,x,y_final+5,fill="#aaaaaa")
            self.gantt_canvas.create_text(x,y_offset-25,text=str(t),anchor='n',font=("Segoe UI",8))
        x_act = inicio_x + t_actual*C_W
        self.gantt_canvas.create_line(x_act, y_offset-15, x_act, y_final+5, fill=COLOR_LINEA_TIEMPO,width=3)
        self.gantt_canvas.create_text(x_act, y_offset-25, text=f"t={t_actual}", fill=COLOR_LINEA_TIEMPO, anchor='s', font=("Segoe UI",10,"bold"))

    # --- RESULTADOS ---
    def mostrar_resultados(self, procesos_ejecutados):
        self.resultados_text.delete(1.0, tk.END)
        resultados_map = {p.get_id(): p for p in procesos_ejecutados}
        encabezado = "ID | Llegada | Ráfaga | Inicio | Fin | Espera | Turnaround\n"
        separador = "-"*80+"\n"
        self.resultados_text.insert(tk.END, encabezado)
        self.resultados_text.insert(tk.END, separador)
        suma_espera = 0; suma_turnaround = 0
        num = len(self.procesos_ingresados_orden)
        for p in self.procesos_ingresados_orden:
            p_r = resultados_map.get(p.get_id())
            if not p_r: continue
            self.resultados_text.insert(tk.END, f"{p_r.get_id():<3} | {p_r.get_llegada():^7} | {p_r.get_ejecucion():^6} | {p_r.get_inicio():^6} | {p_r.get_fin():^3} | {p_r.get_espera():^6} | {p_r.get_sistema():^10}\n")
            suma_espera += p_r.get_espera(); suma_turnaround += p_r.get_sistema()
        avg_esp = suma_espera/num if num>0 else 0
        avg_ta = suma_turnaround/num if num>0 else 0
        self.resultados_text.insert(tk.END, separador)
        self.resultados_text.insert(tk.END, f"Tiempo Total de Ejecución: {self.tiempo_final_simulacion}\n")
        self.resultados_text.insert(tk.END, f"Tiempo Promedio de Espera: {avg_esp:.2f}\n")
        self.resultados_text.insert(tk.END, f"Tiempo Promedio de Turnaround: {avg_ta:.2f}\n")

if __name__ == "__main__":
    try:
        app = AppSJF()
        app.mainloop()
    except Exception as e:
        print(f"Ocurrió un error crítico en la aplicación: {e}")