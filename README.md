[MindUp.html](https://github.com/user-attachments/files/36249047/MindUp.html)
# MindUp
trata de ayudar a los estudiantes a organizar sus tareas
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>MindUp - Tu espacio de estudio</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: Arial, sans-serif;
    }

    body {
      background: #f0f7ff;
      color: #26364a;
      display: flex;
      flex-direction: column;
      min-height: 100vh;
    }

    header {
      background: #a8d8f5;
      padding: 22px;
      text-align: center;
    }

    header h1 {
      font-size: 32px;
      color: #174b72;
    }

    header p {
      margin-top: 8px;
    }

    /* Barra de navegación estilo ventanas/pestañas */
    nav {
      background: #ffffff;
      padding: 12px;
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      gap: 10px;
      box-shadow: 0 2px 8px #d5e5f2;
    }

    nav button.tab-btn {
      background: #eaf4fc;
      color: #28618c;
      border: 2px solid transparent;
      padding: 10px 18px;
      border-radius: 20px;
      font-weight: bold;
      cursor: pointer;
      margin-top: 0;
      transition: all 0.2s;
    }

    nav button.tab-btn:hover {
      background: #d0e8f8;
    }

    nav button.tab-btn.activo {
      background: #327eae;
      color: white;
    }

    .contenedor {
      max-width: 850px;
      width: 100%;
      margin: auto;
      padding: 25px;
      flex: 1;
    }

    /* Control de visibilidad de las ventanas */
    .ventana {
      display: none;
      animation: aparecer 0.3s ease;
    }

    .ventana.activa {
      display: block;
    }

    @keyframes aparecer {
      from { opacity: 0; transform: translateY(8px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .tarjeta {
      background: white;
      padding: 30px;
      border-radius: 15px;
      box-shadow: 0 3px 10px #d9e8f4;
    }

    .tarjeta h2, .tarjeta h3 {
      color: #327eae;
      margin-bottom: 15px;
    }

    .bienvenida {
      text-align: center;
    }

    .accesos-rapidos {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
      gap: 15px;
      margin-top: 25px;
    }

    .mini-card {
      background: #f4f9fd;
      padding: 18px;
      border-radius: 12px;
      border: 1px solid #d5e5f2;
      cursor: pointer;
      transition: transform 0.2s;
    }

    .mini-card:hover {
      transform: translateY(-3px);
      background: #e6f2fc;
    }

    button.accion {
      background: #75bce8;
      color: white;
      border: none;
      padding: 11px 18px;
      border-radius: 8px;
      cursor: pointer;
      margin-top: 12px;
      font-weight: bold;
    }

    button.accion:hover {
      background: #428fbe;
    }

    input, textarea {
      width: 100%;
      padding: 12px;
      margin-top: 10px;
      border: 1px solid #b9d8ec;
      border-radius: 8px;
      font-size: 15px;
    }

    textarea {
      min-height: 120px;
      resize: vertical;
    }

    ul {
      padding-left: 20px;
      margin-top: 15px;
    }

    li {
      margin: 10px 0;
      padding: 8px 12px;
      background: #f7fbff;
      border-radius: 8px;
      border-left: 4px solid #75bce8;
    }

    /* Estilos del temporizador Pomodoro */
    .reloj {
      font-size: 54px;
      font-weight: bold;
      color: #174b72;
      text-align: center;
      margin: 20px 0;
    }

    .controles-reloj {
      display: flex;
      justify-content: center;
      gap: 10px;
    }

    footer {
      background: #a8d8f5;
      text-align: center;
      padding: 20px;
      margin-top: auto;
    }
  </style>
</head>
<body>

  <header>
    <h1> MindUp</h1>
    <p>Organiza tus tareas, aprende y alcanza tus metas.</p>
  </header>

  <!-- Menú de navegación por ventanas -->
  <nav>
    <button class="tab-btn activo" onclick="abrirVentana('inicio', this)"> Inicio</button>
    <button class="tab-btn" onclick="abrirVentana('tareas', this)"> Mis tareas</button>
    <button class="tab-btn" onclick="abrirVentana('horario', this)"> Horario</button>
    <button class="tab-btn" onclick="abrirVentana('pomodoro', this)"> Temporizador</button>
    <button class="tab-btn" onclick="abrirVentana('notas', this)"> Notas rápidas</button>
    <button class="tab-btn" onclick="abrirVentana('ayuda', this)"> Ayuda y consejos</button>
  </nav>

  <div class="contenedor">

    <!-- VENTANA 1: INICIO -->
    <section class="ventana activa" id="inicio">
      <div class="tarjeta bienvenida">
        <h2>¡Bienvenido a MindUp!</h2>
        <p>
          Selecciona una de las ventanas de arriba o elige un acceso rápido para comenzar tu sesión de estudio.
        </p>

        <div class="accesos-rapidos">
          <div class="mini-card" onclick="abrirVentanaPorId('tareas')">
            <h3> Tareas</h3>
            <p>Anota tus pendientes del día.</p>
          </div>
          <div class="mini-card" onclick="abrirVentanaPorId('horario')">
            <h3> Horario</h3>
            <p>Organiza tus materias y horas.</p>
          </div>
          <div class="mini-card" onclick="abrirVentanaPorId('pomodoro')">
            <h3> Enfoque</h3>
            <p>Estudia en bloques de 25 min.</p>
          </div>
          <div class="mini-card" onclick="abrirVentanaPorId('notas')">
            <h3> Apuntes</h3>
            <p>Guarda ideas y resúmenes.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- VENTANA 2: MIS TAREAS -->
    <section class="ventana" id="tareas">
      <div class="tarjeta">
        <h3> Mis tareas</h3>
        <p>Agrega las actividades que necesitas realizar hoy.</p>
        <input type="text" id="nuevaTarea" placeholder="Escribe una tarea...">
        <button class="accion" onclick="agregarTarea()">Agregar tarea</button>
        <ul id="listaTareas"></ul>
      </div>
    </section>

    <!-- VENTANA 3: HORARIO -->
    <section class="ventana" id="horario">
      <div class="tarjeta">
        <h3> Mi horario</h3>
        <p>Organiza tus tiempos de estudio por materia.</p>
        <input type="text" id="materia" placeholder="Nombre de la materia">
        <input type="time" id="hora">
        <button class="accion" onclick="agregarHorario()">Guardar horario</button>
        <ul id="listaHorario"></ul>
      </div>
    </section>

    <!-- VENTANA 4: TEMPORIZADOR POMODORO (NUEVA) -->
    <section class="ventana" id="pomodoro">
      <div class="tarjeta" style="text-align: center;">
        <h3> Temporizador de Estudio (Pomodoro)</h3>
        <p>Concéntrate durante 25 minutos sin distracciones y luego toma un descanso.</p>
        <div class="reloj" id="tiempoPantalla">25:00</div>
        <div class="controles-reloj">
          <button class="accion" onclick="iniciarReloj()">Iniciar</button>
          <button class="accion" style="background: #e89b75;" onclick="pausarReloj()">Pausar</button>
          <button class="accion" style="background: #95a5a6;" onclick="reiniciarReloj()">Reiniciar</button>
        </div>
      </div>
    </section>

    <!-- VENTANA 5: NOTAS RÁPIDAS (NUEVA) -->
    <section class="ventana" id="notas">
      <div class="tarjeta">
        <h3> Notas rápidas</h3>
        <p>Escribe apuntes, fórmulas o recordatorios importantes.</p>
        <input type="text" id="tituloNota" placeholder="Título de la nota...">
        <textarea id="contenidoNota" placeholder="Escribe aquí tus apuntes..."></textarea>
        <button class="accion" onclick="agregarNota()">Guardar nota</button>
        <ul id="listaNotas"></ul>
      </div>
    </section>

    <!-- VENTANA 6: AYUDA Y CONSEJOS -->
    <section class="ventana" id="ayuda">
      <div class="tarjeta">
        <h3> Ayuda escolar</h3>
        <p>¿Tienes dudas sobre alguna materia? Escribe el tema que necesitas estudiar.</p>
        <textarea id="duda" placeholder="Escribe tu duda..."></textarea>
        <button class="accion" onclick="mostrarDuda()">Enviar duda</button>
        <p id="respuesta" style="margin-top: 12px; font-weight: bold; color: #327eae;"></p>

        <hr style="margin: 25px 0; border: 0; border-top: 1px solid #d5e5f2;">

        <h3>⭐ Consejos de estudio</h3>
        <ul>
          <li>Organiza tus actividades antes de empezar.</li>
          <li>Estudia en un lugar tranquilo y bien iluminado.</li>
          <li>Toma pequeños descansos de 5 minutos cada media hora.</li>
          <li>Repasa lo aprendido al finalizar el día.</li>
          <li>Evita dejar todo para el último día.</li>
        </ul>
      </div>
    </section>

  </div>

  <footer>
    <p>© 2026 MindUp | Aprende a tu propio ritmo </p>
  </footer>

  <script>
    // Función para cambiar entre ventanas desde el menú superior
    function abrirVentana(idVentana, botonPresionado) {
      let ventanas = document.querySelectorAll(".ventana");
      ventanas.forEach(v => v.classList.remove("activa"));

      let botones = document.querySelectorAll(".tab-btn");
      botones.forEach(b => b.classList.remove("activo"));

      document.getElementById(idVentana).classList.add("activa");
      botonPresionado.classList.add("activo");
    }

    // Función para cambiar de ventana desde las tarjetas de inicio
    function abrirVentanaPorId(idVentana) {
      let botones = document.querySelectorAll(".tab-btn");
      botones.forEach(b => {
        if (b.getAttribute("onclick").includes(idVentana)) {
          abrirVentana(idVentana, b);
        }
      });
    }

    // Funciones de Tareas
    function agregarTarea() {
      let tarea = document.getElementById("nuevaTarea").value;
      if (tarea.trim() !== "") {
        let li = document.createElement("li");
        li.textContent = tarea;
        document.getElementById("listaTareas").appendChild(li);
        document.getElementById("nuevaTarea").value = "";
      } else {
        alert("Escribe una tarea primero.");
      }
    }

    // Funciones de Horario
    function agregarHorario() {
      let materia = document.getElementById("materia").value;
      let hora = document.getElementById("hora").value;
      if (materia.trim() !== "" && hora !== "") {
        let li = document.createElement("li");
        li.textContent = materia + " - " + hora;
        document.getElementById("listaHorario").appendChild(li);
        document.getElementById("materia").value = "";
        document.getElementById("hora").value = "";
      } else {
        alert("Completa la materia y la hora.");
      }
    }

    // Funciones de Notas Rápidas
    function agregarNota() {
      let titulo = document.getElementById("tituloNota").value;
      let contenido = document.getElementById("contenidoNota").value;
      if (titulo.trim() !== "" && contenido.trim() !== "") {
        let li = document.createElement("li");
        li.innerHTML = "<strong>" + titulo + ":</strong> " + contenido;
        document.getElementById("listaNotas").appendChild(li);
        document.getElementById("tituloNota").value = "";
        document.getElementById("contenidoNota").value = "";
      } else {
        alert("Escribe un título y el contenido de la nota.");
      }
    }

    // Función de Ayuda
    function mostrarDuda() {
      let duda = document.getElementById("duda").value;
      if (duda.trim() !== "") {
        document.getElementById("respuesta").textContent = "¡Tu duda ha sido registrada! Recuerda investigar y repasar el tema. ";
        document.getElementById("duda").value = "";
      } else {
        alert("Escribe tu duda primero.");
      }
    }

    // Funciones del Temporizador Pomodoro
    let segundosRestantes = 25 * 60;
    let intervalo = null;

    function actualizarPantallaReloj() {
      let minutos = Math.floor(segundosRestantes / 60);
      let segundos = segundosRestantes % 60;
      document.getElementById("tiempoPantalla").textContent = 
        (minutos < 10 ? "0" : "") + minutos + ":" + (segundos < 10 ? "0" : "") + segundos;
    }

    function iniciarReloj() {
      if (intervalo !== null) return;
      intervalo = setInterval(() => {
        if (segundosRestantes > 0) {
          segundosRestantes--;
          actualizarPantallaReloj();
        } else {
          clearInterval(intervalo);
          intervalo = null;
          alert("¡Tiempo terminado! Tómate un descanso de 5 minutos. ");
        }
      }, 1000);
    }

    function pausarReloj() {
      clearInterval(intervalo);
      intervalo = null;
    }

    function reiniciarReloj() {
      pausarReloj();
      segundosRestantes = 25 * 60;
      actualizarPantallaReloj();
    }
  </script>

</body>
</html>
