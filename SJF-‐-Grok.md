```python

# ===============================================
# SIMULADOR SJF - VERSIÓN FINAL 100% FUNCIONANDO
# Explicación completa de la lógica de programación incluida como comentarios
# ===============================================

import tkinter as tk
from tkinter import ttk, messagebox, scrolledtext

# =============================================================================
# 1. CLASE PROCESO: Representa cada proceso del sistema
# =============================================================================
class Proceso:
    def __init__(self, id_proc, llegada, rafaga):
        self.id = str(id_proc).upper()      # ID del proceso (ej: A, B, P1)
        self.llegada = int(llegada)         # Tiempo de llegada al sistema
        self.rafaga = int(rafaga)           # Tiempo de ejecución (ráfaga)
        self.inicio = -1                    # Momento en que comienza a ejecutarse
        self.fin = -1                       # Momento en que termina su ejecución

# =============================================================================
# 2. CLASE PRINCIPAL: AppSJF - Simulador completo con interfaz gráfica
# =============================================================================
class AppSJF(tk.Tk):
    def __init__(self):
        super().__init__()
        self.title("Simulador SJF - Animación Real")
        self.geometry("1750x980")
        self.minsize(1300, 750)
        try: self.state('zoomed')
        except: pass

        # Estructuras de datos principales
        self.procesos = {}          # Diccionario: ID → objeto Proceso
        self.resultado = []         # Lista ordenada de procesos ejecutados (para Gantt)
        self.animando = False       # Control de la animación
        self.tiempo_actual = 0      # Tiempo simulado actual
        self.velocidad = 1000       # Velocidad de animación en milisegundos

        self.crear_interfaz()
        self.cargar_valores_por_defecto()

    # =============================================================================
    # 3. CREACIÓN DE LA INTERFAZ GRÁFICA
    # =============================================================================
    def crear_interfaz(self):
        main = ttk.Frame(self, padding=20)
        main.pack(fill="both", expand=True)
        main.grid_columnconfigure(1, weight=True)
        main.grid_rowconfigure(0, weight=1)

        # Panel izquierdo: controles y lista de procesos
        izq = ttk.LabelFrame(main, text=" Controles y Procesos ", padding=15)
        izq.grid(row=0, column=0, sticky="nsew", padx=(0,20))

        # Formulario para agregar procesos
        form = ttk.Frame(izq)
        form.pack(fill="x", pady=(0,15))
        self.id_var = tk.StringVar()
        self.llegada_var = tk.StringVar(value="0")
        self.rafaga_var = tk.StringVar(value="5")
        for i, (txt, var) in enumerate([("ID:", self.id_var), ("Llegada:", self.llegada_var), ("Ráfaga:", self.rafaga_var)]):
            ttk.Label(form, text=txt).grid(row=i, column=0, sticky="w", pady=6)
            ttk.Entry(form, textvariable=var, width=12).grid(row=i, column=1, padx=(15,0), pady=6, sticky="w")
        ttk.Button(form, text="Agregar Proceso", command=self.agregar_proceso).grid(row=3, column=0, columnspan=2, pady=10, sticky="ew")

        # Tabla que muestra todos los procesos ingresados
        self.tree = ttk.Treeview(izq, columns=("ID","Llegada","Rafaga"), show="headings", height=15)
        for c, t in zip(("ID","Llegada","Rafaga"), ("ID", "Llegada", "Ráfaga")):
            self.tree.heading(c, text=t)
            self.tree.column(c, width=110, anchor="center")
        self.tree.pack(fill="both", expand=True, pady=10)

        # Botones de control
        btns = ttk.Frame(izq)
        btns.pack(fill="x", pady=8)
        ttk.Button(btns, text="Eliminar Seleccionado (Del)", command=self.eliminar_seleccionado).pack(fill="x", pady=4)
        ttk.Button(btns, text="Limpiar Todo", command=self.limpiar_todo).pack(fill="x", pady=4)
        ttk.Button(btns, text="Valores por Defecto", command=self.cargar_valores_por_defecto).pack(fill="x", pady=4)
        ttk.Button(btns, text="Ejecutar Completo (F5)", command=self.ejecutar_completo).pack(fill="x", pady=4)
        ttk.Button(btns, text="Animación Real (F6)", command=self.iniciar_animacion).pack(fill="x", pady=4)
        ttk.Button(btns, text="Pausar / Reanudar", command=lambda: setattr(self, "animando", not self.animando)).pack(fill="x", pady=4)

        # Panel derecho: diagrama de Gantt y resultados
        der = ttk.Frame(main)
        der.grid(row=0, column=1, sticky="nsew")
        der.grid_rowconfigure(0, weight=1)

        self.lbl_tiempo = tk.Label(der, text="Tiempo: 0", font=("Consolas", 32, "bold"), fg="#e74c3c", bg="#f8f9fa")
        self.lbl_tiempo.pack(pady=(0,10))
        tk.Label(der, text="Diagrama de Gantt", font=("Segoe UI", 22, "bold"), fg="#2980b9").pack(anchor="w")

        canvas_frame = tk.Frame(der)
        canvas_frame.pack(fill="both", expand=True)
        self.canvas = tk.Canvas(canvas_frame, bg="white")
        self.canvas.pack(fill="both", expand=True)
        self.canvas.bind("<Configure>", lambda e: self.dibujar_gantt())  # Redibuja al cambiar tamaño

        res = ttk.LabelFrame(der, text=" Resultados Finales ", padding=10)
        res.pack(fill="x", pady=(15,0))
        self.txt_resultados = scrolledtext.ScrolledText(res, height=9, font=("Consolas", 11))
        self.txt_resultados.pack(fill="x")

        # Atajos de teclado
        self.bind("<Delete>", lambda e: self.eliminar_seleccionado())
        self.bind("<F5>", lambda e: self.ejecutar_completo())
        self.bind("<F6>", lambda e: self.iniciar_animacion())

    # =============================================================================
    # 4. GESTIÓN DE PROCESOS (Agregar, eliminar, limpiar, cargar por defecto)
    # =============================================================================
    def limpiar_todo(self):
        if messagebox.askyesno("Limpiar Todo", "¿Estás seguro de borrar TODOS los procesos?"):
            self.tree.delete(*self.tree.get_children())
            self.procesos.clear()
            self.resultado.clear()
            self.txt_resultados.delete(1.0, "end")
            self.canvas.delete("all")
            self.lbl_tiempo.config(text="Tiempo: 0")
            self.tiempo_actual = 0

    def cargar_valores_por_defecto(self):
        self.limpiar_todo()
        datos = [("A",0,3), ("B",2,4), ("C",3,5), ("D",6,7), ("E",4,3)]
        for idp, l, r in datos:
            p = Proceso(idp, l, r)
            self.procesos[idp] = p
            self.tree.insert("", "end", iid=idp, values=(idp, l, r))

    def eliminar_seleccionado(self):
        seleccion = self.tree.selection()
        if not seleccion:
            messagebox.showwarning("Error", "Selecciona al menos un proceso")
            return
        for iid in seleccion:
            self.tree.delete(iid)
            self.procesos.pop(iid, None)
        self.resultado = []
        self.dibujar_gantt()

    def agregar_proceso(self):
        idp = self.id_var.get().strip().upper()
        if not idp:
            messagebox.showwarning("Error", "El ID no puede estar vacío")
            return
        if idp in self.procesos:
            messagebox.showwarning("Error", "Ya existe ese ID")
            return
        try:
            l = int(self.llegada_var.get())
            r = int(self.rafaga_var.get())
            if l < 0 or r <= 0: raise ValueError
        except:
            messagebox.showerror("Error", "Llegada y ráfaga deben ser números positivos")
            return
        
        p = Proceso(idp, l, r)
        self.procesos[idp] = p
        self.tree.insert("", "end", iid=idp, values=(idp, l, r))
        self.id_var.set("")
        self.llegada_var.set("0")
        self.rafaga_var.set("5")

    # =============================================================================
    # 5. ALGORITMO SJF NO APROPIATIVO (Lógica principal de planificación)
    # =============================================================================
    def ejecutar_sjf(self):
        if not self.procesos:
            messagebox.showwarning("Error", "No hay procesos")
            return
        procesos = sorted(self.procesos.values(), key=lambda p: p.llegada)
        pendientes = procesos[:]    # Procesos que aún no han llegado
        listos = []                 # Cola de procesos listos para ejecutar
        tiempo = 0                  # Tiempo actual de simulación
        orden = []                  # Orden final de ejecución

        while pendientes or listos:
            # 1. Llegada de nuevos procesos
            while pendientes and pendientes[0].llegada <= tiempo:
                listos.append(pendientes.pop(0))
            
            # 2. Selección del proceso más corto (SJF)
            if listos:
                proc = min(listos, key=lambda p: (p.rafaga, p.llegada))  # El de menor ráfaga
                listos.remove(proc)
                proc.inicio = tiempo                        # Momento de inicio
                tiempo += proc.rafaga                       # Avanza el tiempo
                proc.fin = tiempo                           # Momento de finalización
                orden.append(proc)
            
            # 3. Si no hay listos, avanzar al siguiente arrivo
            elif pendientes:
                tiempo = pendientes[0].llegada

        self.resultado = orden
        self.mostrar_resultados()

    # =============================================================================
    # 6. EJECUCIÓN Y ANIMACIÓN
    # =============================================================================
    def ejecutar_completo(self):
        self.ejecutar_sjf()
        if self.resultado:
            self.tiempo_actual = self.resultado[-1].fin
            self.dibujar_gantt()

    def iniciar_animacion(self):
        if not self.procesos or self.animando: return
        self.ejecutar_sjf()
        self.tiempo_actual = 0
        self.animando = True
        self.animar()

    def animar(self):
        if not self.animando: return
        if self.tiempo_actual > self.resultado[-1].fin:
            self.animando = False
            return
        self.lbl_tiempo.config(text=f"Tiempo: {self.tiempo_actual}")
        self.dibujar_gantt()
        self.tiempo_actual += 1
        self.after(self.velocidad, self.animar)

    # =============================================================================
    # 7. CÁLCULO Y MUESTRA DE RESULTADOS FINALES
    # =============================================================================
    def mostrar_resultados(self):
        txt = "Proceso   Llegada   Ráfaga   Inicio   Fin   Espera   Turnaround\n"
        txt += "────────────────────────────────────────────────────────────────────\n"
        te = tt = 0
        for p in self.resultado:
            espera = p.inicio - p.llegada
            turn = p.fin - p.llegada
            txt += f"{p.id:8} {p.llegada:9} {p.rafaga:9} {p.inicio:8} {p.fin:6} {espera:8} {turn:10}\n"
            te += espera; tt += turn
        n = len(self.resultado)
        txt += "────────────────────────────────────────────────────────────────────\n"
        txt += f"Promedio Espera: {te/n:.2f}          Turnaround: {tt/n:.2f}\n"
        self.txt_resultados.delete(1.0, "end")
        self.txt_resultados.insert("end", txt)

    # =============================================================================
    # 8. DIAGRAMA DE GANTT CON ANIMACIÓN REAL (Solo se ve hasta la línea roja)
    # =============================================================================
    def dibujar_gantt(self):
        self.canvas.delete("all")
        if not self.resultado: return

        w = self.canvas.winfo_width()
        h = self.canvas.winfo_height()
        margen_izq = 140
        margen_top = 100
        alto_fila = 75
        max_t = self.resultado[-1].fin
        escala = (w - margen_izq - 100) / max_t

        # Eje de tiempo
        self.canvas.create_line(margen_izq, 60, w-50, 60, fill="#666", width=3)
        for t in range(0, max_t+1, 2):
            x = margen_izq + t * escala
            self.canvas.create_line(x, 50, x, 70, fill="#999")
            self.canvas.create_text(x, 40, text=str(t), font=("Consolas", 11, "bold"))

        # Línea roja: tiempo actual (solo se dibuja hasta aquí)
        x_actual = margen_izq + self.tiempo_actual * escala
        self.canvas.create_line(x_actual, 50, x_actual, h-50, fill="#e74c3c", width=5)

        # Determina qué proceso se está ejecutando en este momento
        ejecutando = next((p for p in self.resultado if p.inicio <= self.tiempo_actual < p.fin), None)

        # Dibuja cada proceso fila por fila
        for idx, p in enumerate(sorted(self.procesos.values(), key=lambda x: x.id)):
            y = margen_top + idx * alto_fila
            self.canvas.create_text(margen_izq - 90, y + 35, text=p.id, font=("Segoe UI", 18, "bold"), anchor="e")
            x_max = x_actual  # Solo se dibuja hasta el tiempo actual

            if self.tiempo_actual < p.llegada:
                # Estado: No llegado → gris
                x0 = margen_izq
                x1 = min(x_max, margen_izq + p.llegada * escala)
                if x1 > x0:
                    self.canvas.create_rectangle(x0, y+15, x1, y+55, fill="#e0e0e0", outline="#bbb")
                    if x1 - x0 > 60:
                        self.canvas.create_text((x0+x1)/2, y+35, text="No llegado", fill="#666")
            else:
                x_llegada = margen_izq + p.llegada * escala
                x_inicio = margen_izq + p.inicio * escala if p.inicio != -1 else x_max

                # Estado: En espera → naranja
                espera_x1 = min(x_inicio, x_max)
                if espera_x1 > x_llegada:
                    self.canvas.create_rectangle(x_llegada, y+15, espera_x1, y+55, fill="#ff9800", outline="#e67e22")
                    if espera_x1 - x_llegada > 50:
                        self.canvas.create_text((x_llegada + espera_x1)/2, y+35, text="En espera", fill="white")

                # Estado: Ejecutando ahora → verde brillante
                if p == ejecutando:
                    self.canvas.create_rectangle(x_inicio, y+15, x_max, y+55, fill="#4caf50", outline="#2e7d32", width=5)
                    self.canvas.create_text((x_inicio + x_max)/2, y+35, text=f"EJECUTANDO {p.id}", fill="white", font=("Segoe UI", 13, "bold"))

                # Estado: Ya terminado → verde oscuro
                elif p.fin <= self.tiempo_actual:
                    x_fin = margen_izq + p.fin * escala
                    self.canvas.create_rectangle(x_inicio, y+15, x_fin, y+55, fill="#2e7d32", outline="#1b5e20", width=3)
                    if x_fin - x_inicio > 40:
                        self.canvas.create_text((x_inicio + x_fin)/2, y+35, text=f"{p.id} [{p.inicio}→{p.fin}]", fill="white")

# =============================================================================
# INICIO DEL PROGRAMA
# =============================================================================
if __name__ == "__main__":
    app = AppSJF()
    app.mainloop()