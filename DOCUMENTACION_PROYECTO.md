# 📋 Documentación del Proyecto ByteStore

## 🏪 Descripción General
ByteStore es una tienda en línea de productos tecnológicos desarrollada con HTML, CSS, JavaScript y PHP. El proyecto incluye funcionalidades de facturación, galería de productos interactiva y sistema de carrito de compras.

---

## 🧾 Sistema de Facturación

### 📄 Archivo: `factura.php`

#### **Funcionalidades Principales:**
- Generación automática de números de factura
- Cálculo automático de impuestos (ISV 15%)
- Integración con carrito de compras
- Diseño responsive y profesional
- Funcionalidad de impresión/PDF

#### **Estructura del Código:**

```php
<?php
// Obtener datos de la factura desde la URL
$factura_numero = isset($_GET['numero']) ? $_GET['numero'] : date('Y') . str_pad(mt_rand(1, 9999), 4, '0', STR_PAD_LEFT);
$cliente_nombre = isset($_GET['cliente']) ? $_GET['cliente'] : 'Cliente';
$cliente_direccion = isset($_GET['direccion']) ? $_GET['direccion'] : 'Dirección';
$cliente_telefono = isset($_GET['telefono']) ? $_GET['telefono'] : 'Teléfono';
$productos_json = isset($_GET['productos']) ? $_GET['productos'] : '[]';

// Decodificar productos del carrito
$productos = json_decode($productos_json, true);

// Calcular subtotal, ISV y total
$subtotal = 0;
foreach ($productos as $producto) {
    $subtotal += $producto['price'] * $producto['quantity'];
}
$isv = $subtotal * 0.15;
$total = $subtotal + $isv;
?>
```

#### **Características del Diseño:**
- **Header**: Información de la empresa con gradiente azul
- **Sección Cliente**: Datos del comprador en tarjeta destacada
- **Tabla de Productos**: Lista detallada con cantidades y precios
- **Totales**: Cálculos automáticos de subtotal, ISV y total
- **Footer**: Información de contacto y botón de retorno

#### **Funcionalidades JavaScript:**
```javascript
// Limpiar carrito después de generar factura
function limpiarCarrito() {
    localStorage.removeItem('byteStoreCart');
    localStorage.removeItem('byteStoreTotalToPay');
}

// Auto-redirect después de 10 segundos
setTimeout(function() {
    if (!window.matchMedia('print').matches) {
        console.log('Factura generada exitosamente');
    }
}, 10000);
```

---

## 🖼️ Galería de Imágenes de Productos

### 📁 Archivos Modificados:

#### **1. `index.html` - Nueva Sección de Galería**
```html
<!-- SECCIÓN DE BIBLIOTECA DE IMÁGENES DE PRODUCTOS -->
<section class="product-gallery">
    <div class="container">
        <h2>Galería de Productos</h2>
        <p class="gallery-description">Explora nuestra colección completa de productos tecnológicos</p>
        <div class="gallery-grid">
            <div class="gallery-item" data-image="Imagenes/Ryzen7.png" data-title="Procesador Ryzen 7">
                <img src="Imagenes/Ryzen7.png" alt="Procesador Ryzen 7">
                <div class="gallery-overlay">
                    <i class="fas fa-search-plus"></i>
                </div>
            </div>
            <!-- Más elementos de galería... -->
        </div>
    </div>
</section>

<!-- Modal para mostrar imagen ampliada -->
<div id="imageModal" class="image-modal">
    <div class="modal-content">
        <span class="close-modal">&times;</span>
        <img id="modalImage" src="" alt="">
        <div class="modal-caption">
            <h3 id="modalTitle"></h3>
        </div>
    </div>
</div>
```

#### **2. `css/home.css` - Estilos de la Galería**
```css
/* --- SECCIÓN DE GALERÍA DE PRODUCTOS --- */
.product-gallery {
    background-color: #f8f9fa;
    padding: 80px 0;
}

.gallery-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
    gap: 20px;
    margin-top: 40px;
}

.gallery-item {
    position: relative;
    background: white;
    border-radius: 10px;
    overflow: hidden;
    box-shadow: 0 4px 15px rgba(0,0,0,0.1);
    transition: transform 0.3s ease, box-shadow 0.3s ease;
    cursor: pointer;
}

.gallery-item:hover {
    transform: translateY(-5px);
    box-shadow: 0 8px 25px rgba(0,0,0,0.15);
}

/* --- MODAL PARA IMAGEN AMPLIADA --- */
.image-modal {
    display: none;
    position: fixed;
    z-index: 9999;
    left: 0;
    top: 0;
    width: 100%;
    height: 100%;
    background-color: rgba(0, 0, 0, 0.9);
    backdrop-filter: blur(5px);
}
```

#### **3. `js/main.js` - Funcionalidad JavaScript**
```javascript
// --- GALERÍA DE IMÁGENES MODAL ---
const modal = document.getElementById('imageModal');
const modalImg = document.getElementById('modalImage');
const modalTitle = document.getElementById('modalTitle');
const closeModal = document.querySelector('.close-modal');

// Función para abrir el modal
function openModal(imageSrc, title) {
    modalImg.src = imageSrc;
    modalTitle.textContent = title;
    modal.style.display = 'flex';
    document.body.style.overflow = 'hidden';
}

// Event listeners para los elementos de la galería
document.querySelectorAll('.gallery-item').forEach(item => {
    item.addEventListener('click', function() {
        const imageSrc = this.getAttribute('data-image');
        const title = this.getAttribute('data-title');
        openModal(imageSrc, title);
    });
});

// Navegación con flechas del teclado
document.addEventListener('keydown', function(e) {
    if (modal.style.display === 'flex') {
        if (e.key === 'ArrowLeft') {
            // Imagen anterior
            currentImageIndex = (currentImageIndex - 1 + galleryItems.length) % galleryItems.length;
            const prevItem = galleryItems[currentImageIndex];
            openModal(prevItem.getAttribute('data-image'), prevItem.getAttribute('data-title'));
        } else if (e.key === 'ArrowRight') {
            // Imagen siguiente
            currentImageIndex = (currentImageIndex + 1) % galleryItems.length;
            const nextItem = galleryItems[currentImageIndex];
            openModal(nextItem.getAttribute('data-image'), nextItem.getAttribute('data-title'));
        }
    }
});
```

### 🎯 **Características de la Galería:**
- **Grid Responsive**: Se adapta automáticamente al tamaño de pantalla
- **Efectos Hover**: Elevación y overlay con ícono de lupa
- **Modal Interactivo**: Imagen ampliada a pantalla completa
- **Navegación por Teclado**: Flechas izquierda/derecha para navegar
- **Cierre Múltiple**: Botón X, clic fuera, tecla Escape
- **Prevención de Scroll**: Bloquea el scroll cuando el modal está abierto

---

## 🚀 Proceso de Subida a GitHub

### 📋 **Paso a Paso:**

#### **1. Inicializar Repositorio Git (Primera vez)**
```bash
# Navegar al directorio del proyecto
cd /c/xampp/htdocs/Suministros-Dayana

# Inicializar repositorio Git
git init

# Agregar todos los archivos al staging
git add .

# Crear primer commit
git commit -m "🎉 Commit inicial: Proyecto ByteStore completo"
```

#### **2. Crear Repositorio en GitHub**
1. Ir a [GitHub.com](https://github.com)
2. Hacer clic en "New repository"
3. Nombrar el repositorio: `ByteStore-Tienda-Tecnologica`
4. **NO** inicializar con README (ya tenemos archivos)
5. Hacer clic en "Create repository"

#### **3. Conectar Repositorio Local con GitHub**
```bash
# Agregar el repositorio remoto (reemplazar USERNAME con tu usuario)
git remote add origin https://github.com/USERNAME/ByteStore-Tienda-Tecnologica.git

# Verificar que se agregó correctamente
git remote -v

# Subir el código a GitHub
git branch -M main
git push -u origin main
```

#### **4. Archivo .gitignore (Opcional pero Recomendado)**
Crear archivo `.gitignore` en la raíz del proyecto:
```gitignore
# Archivos del sistema
.DS_Store
Thumbs.db

# Archivos de configuración local
config.php
.env

# Logs
*.log

# Archivos temporales
*.tmp
*.temp

# Archivos de backup
*.bak
*.backup

# Directorios de dependencias (si se usan)
node_modules/
vendor/
```

#### **5. Actualizaciones Futuras**
```bash
# Verificar cambios
git status

# Agregar cambios
git add .

# Crear commit con mensaje descriptivo
git commit -m "✨ Nueva funcionalidad: Galería de productos interactiva"

# Subir cambios
git push origin main
```

### 🔧 **Comandos Git Útiles:**

```bash
# Ver historial de commits
git log --oneline

# Ver diferencias en archivos
git diff

# Crear nueva rama
git checkout -b nueva-funcionalidad

# Cambiar entre ramas
git checkout main

# Fusionar rama
git merge nueva-funcionalidad

# Ver estado del repositorio
git status
```

---

## 📁 Estructura del Proyecto

```
Suministros-Dayana/
├── 📄 index.html              # Página principal con galería
├── 📄 factura.php             # Sistema de facturación
├── 📄 productos.html          # Catálogo de productos
├── 📄 carrito.html            # Carrito de compras
├── 📄 login.html              # Sistema de autenticación
├── 📄 registro.html           # Registro de usuarios
├── 📁 css/
│   ├── styles.css             # Estilos principales
│   ├── home.css               # Estilos específicos del home
│   ├── productos.css          # Estilos de productos
│   └── responsive.css         # Media queries
├── 📁 js/
│   ├── main.js                # JavaScript principal
│   ├── mini-cart.js           # Funcionalidad del carrito
│   └── productos-filters.js   # Filtros de productos
├── 📁 php/
│   ├── db_config.php          # Configuración de base de datos
│   ├── submit_registration.php # Procesamiento de registros
│   └── submit_pago.php        # Procesamiento de pagos
├── 📁 Imagenes/               # Galería de productos
│   ├── Ryzen7.png
│   ├── Audifonos.webp
│   ├── MonitorG.jpg
│   └── ... (más imágenes)
└── 📄 README.md               # Documentación del proyecto
```

---

## 🎯 Funcionalidades Implementadas

### ✅ **Sistema de Facturación:**
- Generación automática de facturas
- Cálculo de impuestos
- Integración con carrito
- Diseño profesional
- Funcionalidad de impresión

### ✅ **Galería de Productos:**
- Grid responsive
- Modal interactivo
- Navegación por teclado
- Efectos visuales
- Todas las imágenes incluidas

### ✅ **Carrito de Compras:**
- Agregar/eliminar productos
- Cálculo de totales
- Persistencia en localStorage
- Integración con facturación

### ✅ **Diseño Responsive:**
- Adaptable a móviles
- Tablets y desktop
- Navegación intuitiva
- Interfaz moderna

---

## 🔧 Tecnologías Utilizadas

- **Frontend**: HTML5, CSS3, JavaScript ES6+
- **Backend**: PHP 7.4+
- **Base de Datos**: MySQL (configurado en db_config.php)
- **Iconos**: FontAwesome 6.0.0
- **Fuentes**: Google Fonts (Inter)
- **Control de Versiones**: Git & GitHub

---

## 📞 Soporte y Contacto

Para cualquier consulta sobre el proyecto:
- **Email**: info@bytestore.com
- **GitHub**: [Repositorio del Proyecto]
- **Documentación**: Este archivo README.md

---

*Documentación creada el: $(date)*
*Versión del proyecto: 1.0.0*
