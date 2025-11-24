 ```python

import tkinter as tk
from tkinter import ttk, messagebox, scrolledtext

# ====================== PALETA DE COLORES ======================
LIGHT = {
    "bg": "#f4f7f6", "panel": "#ffffff", "text": "#333333",
    "fondo_lienzo": "#F5F5F5",
    "ejecucion_actual": "#00C853",
    "espera": "#FF9800",
    "no_llegado": "#E0E0E0",
    "fin": "#388E3C",
    "linea_roja": "#E53935"
}

class Proceso:
    def __init__(self, id_proc, llegada, rafaga):
        self.id = str(id_proc).upper()
        self.llegada = int(llegada)
        self.rafaga = int(rafaga)
        self.inicio = -1
        self.fin = -1
        self.espera = 0
        self.turnaround = 0

    def calcular(self):
        if self.inicio != -1 and self.fin != -1:
            self.espera = max(0, self.inicio - self.llegada)
            self.turnaround = self.fin - self.llegada

class PlanificadorSJF:
    def __init__(self, procesos):
        self.procesos = sorted(procesos, key=lambda p: p.llegada)
        self.tiempo_actual = 0
        self.orden = []

    def ejecutar(self):
        pendientes = self.procesos[:]
        listos = []
        while pendientes or listos:
            i = 0
            while i < len(pendientes):
                if pendientes[i].llegada <= self.tiempo_actual:
                    listos.append(pendientes.pop(i))
                else:
                    i += 1
            if listos:
                proc = min(listos, key=lambda p: (p.rafaga, p.llegada))
                listos.remove(proc)
                if self.tiempo_actual < proc.llegada:
                    self.tiempo_actual = proc.llegada
                proc.inicio = self.tiempo_actual
                self.tiempo_actual += proc.rafaga
                proc.fin = self.tiempo_actual
                proc.calcular()
                self.orden.append(proc)
            elif pendientes:
                self.tiempo_actual = pendientes[0].llegada
        return self.orden

# ========================= APLICACIÓN =========================
class AppSJF(tk.Tk):
    def __init__(self):
        super().__init__()
        self.title("Simulador SJF Animado - 2025")
        self.geometry("1700x950")
        self.colors = LIGHT

        self.procesos = {}
        self.resultado = []
        self.animando = False
        self.tiempo_actual = 0
        self.velocidad = 1000  # ms por segundo simulado

        self.crear_interfaz()
        self.cargar_procesos_iniciales()

    # ===================== PROCESOS A-E POR DEFECTO =====================
    def cargar_procesos_iniciales(self):
        self.limpiar_todo()
        datos = [
            ("A", 0, 3),
            ("B", 2, 4),
            ("C", 3, 5),
            ("D", 6, 7),
            ("E", 4, 3)
        ]
        for idp, l, r in datos:
            self.agregar_proceso(idp, l, r, tabla=True)

    # =========================== INTERFAZ ================================
    def crear_interfaz(self):
        main = ttk.Frame(self, padding=20)
        main.pack(fill="both", expand=True)
        main.grid_columnconfigure(1, weight=5)
        main.grid_rowconfigure(0, weight=1)

        # PANEL IZQUIERDO
        izq = ttk.Frame(main)
        izq.grid(row=0, column=0, sticky="nsew", padx=(0, 20))
        ttk.Label(izq, text="Panel de Control", font=("Segoe UI", 18, "bold")).pack(pady=(0, 20))

        # FORMULARIO DE AGREGAR
        form = ttk.LabelFrame(izq, text=" Nuevo Proceso ", padding=15)
        form.pack(fill="x", pady=10)
        self.id_var = tk.StringVar(value="X1")
        self.llegada_var = tk.StringVar(value="0")
        self.rafaga_var = tk.StringVar(value="5")
        campos = [("ID:", self.id_var), ("Llegada:", self.llegada_var), ("Ráfaga:", self.rafaga_var)]
        for i, (txt, var) in enumerate(campos):
            ttk.Label(form, text=txt).grid(row=i, column=0, sticky="w", pady=8)
            ttk.Entry(form, textvariable=var, width=20).grid(row=i, column=1, padx=15, pady=8, sticky="ew")
        ttk.Button(form, text="Agregar", command=self.agregar_proceso_btn).grid(row=3, column=0, columnspan=2, pady=15, sticky="ew")

        # TABLA DE PROCESOS
        ttk.Label(izq, text="Procesos Ingresados", font=("Segoe UI", 14, "bold")).pack(anchor="w", pady=(25, 8))
        tabla_frame = ttk.Frame(izq)
        tabla_frame.pack(fill="both", expand=True, pady=10)
        cols = ("ID", "Llegada", "Rafaga")
        self.tree = ttk.Treeview(tabla_frame, columns=cols, show="headings", height=16)
        for col in cols:
            self.tree.heading(col, text=col)
            self.tree.column(col, width=130, anchor="center")
        scroll_y = ttk.Scrollbar(tabla_frame, orient="vertical", command=self.tree.yview)
        scroll_x = ttk.Scrollbar(tabla_frame, orient="horizontal", command=self.tree.xview)
        self.tree.configure(yscrollcommand=scroll_y.set, xscrollcommand=scroll_x.set)
        self.tree.grid(row=0, column=0, sticky="nsew")
        scroll_y.grid(row=0, column=1, sticky="ns")
        scroll_x.grid(row=1, column=0, sticky="ew")
        tabla_frame.grid_columnconfigure(0, weight=1)

        # BOTONES
        ttk.Button(izq, text="Eliminar Seleccionado", command=self.eliminar_seleccionado).pack(fill="x", pady=4)
        ttk.Button(izq, text="Limpiar Todo", command=self.limpiar_todo).pack(fill="x", pady=4)
        ttk.Button(izq, text="Valores por Defecto", command=self.cargar_procesos_iniciales).pack(fill="x", pady=4)
        ttk.Button(izq, text="Ejecutar Completo (F5)", command=self.ejecutar_completo).pack(fill="x", pady=4)
        ttk.Button(izq, text="Animación Real (F6)", command=self.animar).pack(fill="x", pady=4)
        ttk.Button(izq, text="Pausar/Reanudar", command=self.pausar).pack(fill="x", pady=4)

        # PANEL DERECHO
        der = ttk.Frame(main)
        der.grid(row=0, column=1, sticky="nsew")
        der.grid_columnconfigure(0, weight=1)
        der.grid_rowconfigure(1, weight=1)
        ttk.Label(der, text="Diagrama de Gantt", font=("Segoe UI", 20, "bold")).grid(row=0, column=0, sticky="w", padx=20)
        self.canvas = tk.Canvas(der, bg=self.colors["fondo_lienzo"])
        self.canvas.grid(row=1, column=0, sticky="nsew")

        # RESULTADOS
        ttk.Label(der, text="Resultados", font=("Segoe UI", 14, "bold")).grid(row=2, column=0, sticky="w", padx=20, pady=(10, 0))
        self.txt_resultados = scrolledtext.ScrolledText(der, font=("Consolas", 11), height=12)
        self.txt_resultados.grid(row=3, column=0, sticky="nsew", padx=20, pady=10)

    # ===================== FUNCIONES =====================
    def agregar_proceso_btn(self):
        try:
            idp = self.id_var.get().upper()
            l = int(self.llegada_var.get())
            r = int(self.rafaga_var.get())
        except:
            messagebox.showerror("Error", "Datos inválidos")
            return
        if idp in self.procesos:
            messagebox.showerror("Error", "ID duplicado")
            return
        self.agregar_proceso(idp, l, r)

    def agregar_proceso(self, idp, l, r, tabla=True):
        p = Proceso(idp, l, r)
        self.procesos[idp] = p
        if tabla:
            self.tree.insert("", "end", iid=idp, values=(idp, l, r))

    def eliminar_seleccionado(self):
        sel = self.tree.selection()
        for s in sel:
            self.tree.delete(s)
            self.procesos.pop(s, None)

    def limpiar_todo(self):
        self.tree.delete(*self.tree.get_children())
        self.procesos.clear()
        self.resultado.clear()
        self.canvas.delete("all")
        self.txt_resultados.delete(1.0, "end")

    def ejecutar_completo(self):
        sjf = PlanificadorSJF(list(self.procesos.values()))
        self.resultado = sjf.ejecutar()
        self.tiempo_actual = max(p.fin for p in self.resultado) if self.resultado else 0
        self.mostrar_resultados()
        self.dibujar_gantt(animado=False)

    # ================= ANIMACIÓN =================
    def animar(self):
        if not self.procesos:
            messagebox.showwarning("Atención", "No hay procesos para animar")
            return
        sjf = PlanificadorSJF(list(self.procesos.values()))
        self.resultado = sjf.ejecutar()
        self.tiempo_actual = 0
        self.animando = True
        self._animar_paso()

    def _animar_paso(self):
        if not self.animando:
            return
        max_t = max(p.fin for p in self.resultado)
        if self.tiempo_actual > max_t:
            self.animando = False
            self.mostrar_resultados()
            return
        self.dibujar_gantt(animado=True)
        self.tiempo_actual += 1
        self.after(self.velocidad, self._animar_paso)

    def pausar(self):
        self.animando = not self.animando
        if self.animando:
            self._animar_paso()

    # ============================ RESULTADOS =============================
    def mostrar_resultados(self):
        self.txt_resultados.delete(1.0, "end")
        txt = "Proceso  Llegada  Rafaga  Inicio  Fin  Espera  Turnaround\n"
        txt += "──────────────────────────────────────────────────────────────\n"

        te = tt = 0
        for p in self.resultado:
            txt += f"{p.id:7}  {p.llegada:6}  {p.rafaga:6}  {p.inicio:6}  {p.fin:5}  {p.espera:6}  {p.turnaround:9}\n"
            te += p.espera
            tt += p.turnaround
        n = len(self.resultado)
        if n>0:
            txt += "\nPromedio Espera: {:.2f}\n".format(te/n)
            txt += "Promedio Turnaround: {:.2f}\n".format(tt/n)
            txt += f"Tiempo total CPU: {self.resultado[-1].fin}"
        self.txt_resultados.insert("end", txt)

    # ============================== GANTT ================================
    def dibujar_gantt(self, animado=False):
        self.canvas.delete("all")
        if not self.resultado:
            return

        margen_x = 150
        margen_y = 80
        alto = 60
        escala = 40

        # EJE DE TIEMPO
        max_t = max(p.fin for p in self.resultado)
        self.canvas.create_line(margen_x, margen_y - 40, margen_x + max_t * escala, margen_y - 40, width=3)
        for t in range(max_t + 1):
            x = margen_x + t * escala
            self.canvas.create_line(x, margen_y - 50, x, margen_y - 30)
            self.canvas.create_text(x, margen_y - 60, text=str(t), font=("Consolas", 10))

        # PROCESOS
        for i, p in enumerate(self.resultado):
            y = margen_y + i * (alto + 30)
            self.canvas.create_text(60, y + alto/2, text=p.id, font=("Segoe UI", 18, "bold"))

            # Gris claro → No llegado
            if animado and self.tiempo_actual < p.llegada:
                self.canvas.create_rectangle(
                    margen_x,
                    y,
                    margen_x + self.tiempo_actual * escala,
                    y + alto,
                    fill=self.colors["no_llegado"]
                )

            # Naranja → En espera
            if animado and p.llegada <= self.tiempo_actual < p.inicio:
                self.canvas.create_rectangle(
                    margen_x + p.llegada * escala,
                    y,
                    margen_x + min(self.tiempo_actual, p.inicio) * escala,
                    y + alto,
                    fill=self.colors["espera"]
                )

            # Verde brillante → Ejecutando
            if animado and p.inicio <= self.tiempo_actual < p.fin:
                self.canvas.create_rectangle(
                    margen_x + p.inicio * escala,
                    y,
                    margen_x + min(self.tiempo_actual, p.fin) * escala,
                    y + alto,
                    fill=self.colors["ejecucion_actual"]
                )

            # Verde oscuro → Terminado
            if animado and self.tiempo_actual >= p.fin:
                self.canvas.create_rectangle(
                    margen_x + p.inicio * escala,
                    y,
                    margen_x + p.fin * escala,
                    y + alto,
                    fill=self.colors["fin"]
                )

            # Dibujar bloques completos si no es animación
            if not animado:
                self.canvas.create_rectangle(
                    margen_x + p.inicio * escala,
                    y,
                    margen_x + p.fin * escala,
                    y + alto,
                    fill=self.colors["fin"]
                )
                self.canvas.create_text(
                    margen_x + (p.inicio + p.rafaga/2) * escala,
                    y + alto/2,
                    text=f"{p.inicio} → {p.fin}",
                    font=("Consolas", 12),
                    fill="white"
                )

        # Línea roja actual
        if animado:
            x_roja = margen_x + self.tiempo_actual * escala
            self.canvas.create_line(x_roja, margen_y - 70, x_roja, margen_y + len(self.resultado)*(alto+30), fill=self.colors["linea_roja"], width=3)

        self.canvas.configure(scrollregion=self.canvas.bbox("all"))

# ============================= MAIN ====================================
if __name__ == "__main__":
    app = AppSJF()
    app.mainloop()