<script>
    export let logo = "/static/favicon.png"; // Ruta del logo, puedes cambiarla
  </script>
  
  <nav class="navbar">
    <div class="navbar-content">
      <div class="navbar-logo">
        <img src={logo} alt="Logo de la Empresa" />
      </div>
    </div>
  </nav>
  
  <style>
  .navbar {
    width: 100%;
    height: 60px; 
    position: fixed;
    top: 0;
    right: 0;
    background: white;
    box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
    display: flex;
    justify-content: flex-end; /* Para alinear el logo a la derecha */
    align-items: center;
    padding: 0 20px;
    z-index: 1000; /* Para que quede encima de todo */
  }
  
  .navbar-logo img {
    height: 40px; /* Ajusta el tamaño del logo */
    object-fit: contain;
    cursor: pointer;
  }
  </style>
  