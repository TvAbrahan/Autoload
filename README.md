#  Proyecto: Autocarga con PSR-4 en PHP

##  Descripción

Este proyecto implementa un sistema de autocarga de clases en PHP utilizando el estándar **PSR-4** mediante Composer.
El objetivo es organizar el código usando *namespaces* y permitir la carga automática de clases sin utilizar `require` o `include` manualmente.

---

## ⚙️ Guía de instalación

### 🔧 Requisitos

* PHP 8 o superior
* Composer instalado

### ▶️ Pasos

1. Clonar el repositorio:

```bash
git clone <URL_DEL_REPOSITORIO>
cd AutoCarga
```

2. Instalar dependencias:

```bash
composer install
```

3. Generar el autoload:

```bash
composer dump-autoload
```

4. Ejecutar el archivo de prueba:

```bash
php prueba.php
```

---

## 📁 Estructura de archivos

AutoCarga/
│
├── App/
│   └── User.php
│
├── Database/
│   └── Model/
│       └── ProductModel.php
│
├── vendor/
│
├── composer.json
├── prueba.php
├── README.md
└── .gitignore

---

## 🧠 Relación Namespace - Carpetas

| Namespace       | Carpeta física  |
| --------------- | --------------- |
| App\            | App/            |
| Database\       | Database/       |
| Database\Model\ | Database/Model/ |

### 📌 Ejemplo real del proyecto

Archivo: `Database/Model/ProductModel.php`

```php
<?php

namespace Database\Model;

class ProductModel{

    public function getId(): int
    {
        return 123;
    }
}

Archivo: App/User.php 
```

<?php

namespace *App*;

Class User{

    public function getName():string

    {

        return "Dave";

    }

}

?>

   

---

## ▶️ Uso del autoload

Archivo: `prueba.php`

```php
<?php

use App\User;
use Database\Model\ProductModel;

require "vendor/autoload.php";

$user = new User;
echo $user->getName();
echo "\n";

$product = new ProductModel();
echo $product->getId();
```

---

## 🧪 Prueba de ejecución

### ✅ Resultado esperado:

```
dave
123
```

Esto demuestra que el sistema de autocarga PSR-4 está funcionando correctamente.

---

## 📊 Conclusiones Técnicas

### ✅ 1. Mantenibilidad

El uso de PSR-4 permite agregar nuevas clases fácilmente sin modificar configuraciones globales.
Cada clase se organiza según su namespace, lo que mejora el orden del proyecto.

---

### ⚡ 2. Eficiencia de Memoria (Lazy Loading)

Las clases solo se cargan cuando se utilizan, reduciendo el consumo de memoria y mejorando el rendimiento.

---

### 📏 3. Estandarización

El estándar PSR-4 facilita:

* Organización del código
* Trabajo en equipo
* Escalabilidad del proyecto
* Compatibilidad con frameworks modernos

---

## 🧹 Higiene del repositorio

Se incluye un archivo `.gitignore` con la siguiente configuración:

```
/vendor/
```

Esto evita subir dependencias innecesarias al repositorio, ya que se generan localmente con Composer.

---

## 📌 Autor
Abrahan Tuñon
Proyecto académico – Implementación de Autoload PSR-4 en PHP.
