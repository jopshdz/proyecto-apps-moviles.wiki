# 📖 Wiki del Desarrollador: Persistencia de Datos y Arquitectura en KidQuest

¡Hola, equipo de desarrollo! En este módulo hemos dado un paso crucial: conectar las hermosas interfaces responsivas que diseñamos (estilo Neón y Glassmorphism) con la arquitectura de datos del dispositivo. 

A continuación, documentamos cómo pasamos de nuestros **wireframes** a la persistencia de datos local, implementando una estrategia de almacenamiento dual (SQLite + SharedPreferences) para optimizar el rendimiento de **KidQuest**.

---

## 📐 1. Analizando los Wireframes de KidQuest
En este módulo desarrollamos dos flujos principales y responsivos (Vertical/Horizontal):
1. **`ParentAuthActivity` (Portal de Padres):** Nuestro nuevo punto de entrada (`LAUNCHER`) en el `AndroidManifest`.
2. **`ChildProfileSetupActivity` (Creación de Perfil):** El wireframe clave para la recolección de datos.

Al analizar la pantalla de "Creación de Perfil", identificamos que nuestra base de datos debe almacenar las siguientes entidades:
* **Nombre** del niño (Campo `EditText` de texto).
* **Edad** (Campo `EditText` numérico).
* **Cumpleaños** (Campo `EditText` de fecha).

> **La Regla de Arquitectura:** Cada campo visual de nuestro formulario de perfil se traduce en una columna específica dentro de nuestra base de datos relacional.

---

## 🗄️ 2. Paso 1: El Contrato de Base de Datos (SQLite)
Para guardar de forma permanente los perfiles de los niños (útil si los padres tienen varios hijos), planificamos la arquitectura de SQLite. Para evitar errores de código frágil, definimos nuestro esquema a través de una clase "Contrato":

```kotlin
import android.provider.BaseColumns

// Contrato que define la estructura robusta de KidQuest
object KidProfileContract {
    object ProfileEntry : BaseColumns {
        const val TABLE_NAME = "perfil_nino"
        
        // Columnas mapeadas exactamente desde nuestro Wireframe:
        const val COLUMN_NAME_NOMBRE = "nombre"
        const val COLUMN_NAME_EDAD = "edad"
        const val COLUMN_NAME_CUMPLEANOS = "cumpleanos"
    }
}
```

---
## ⚙️ 3. Paso 2: Construcción Física (SQLiteOpenHelper)
Con el esquema definido, estructuramos la creación de la tabla agregando los tres campos de nuestro formulario.

```kotlin
private const val SQL_CREATE_ENTRIES =
    "CREATE TABLE ${KidProfileContract.ProfileEntry.TABLE_NAME} (" +
    "${BaseColumns._ID} INTEGER PRIMARY KEY," + 
    "${KidProfileContract.ProfileEntry.COLUMN_NAME_NOMBRE} TEXT," + 
    "${KidProfileContract.ProfileEntry.COLUMN_NAME_EDAD} INTEGER," +
    "${KidProfileContract.ProfileEntry.COLUMN_NAME_CUMPLEANOS} TEXT)"  

class KidQuestDbHelper(context: Context) : SQLiteOpenHelper(context, "KidQuest.db", null, 1) {
    override fun onCreate(db: SQLiteDatabase) {
        db.execSQL(SQL_CREATE_ENTRIES)
    }
    override fun onUpgrade(db: SQLiteDatabase, oldVersion: Int, newVersion: Int) {
        db.execSQL("DROP TABLE IF EXISTS ${KidProfileContract.ProfileEntry.TABLE_NAME}")
        onCreate(db)
    }
}
```
---
## ⚡ 4. Paso 3: Estrategia de Almacenamiento Rápido (`SharedPreferences`)
Aunque SQLite es ideal para historiales complejos, en KidQuest necesitamos que el nombre del niño se muestre dinámicamente e instantáneamente en el Tablero de Selección (`LoginActivity`).

Para no saturar la base de datos con consultas de lectura por un solo texto, implementamos SharedPreferences para enlazar nuestro wireframe directamente con la UI.

### A) Guardando los datos desde el Wireframe de Registro
Cuando el padre presiona "¡Comenzar la Aventura!", validamos los campos e inyectamos el nombre en la memoria del dispositivo:

```kotlin
// Dentro de ChildProfileSetupActivity.kt
btnFinishSetup.setOnClickListener {
    val name = etChildName.text.toString().trim()
    val age = etChildAge.text.toString().trim()
    val birthday = etChildBirthday.text.toString().trim()

    if (name.isNotEmpty() && age.isNotEmpty() && birthday.isNotEmpty()) {
        // Almacenamiento local rápido de pares clave-valor
        val sharedPreferences = getSharedPreferences("KidQuestPrefs", Context.MODE_PRIVATE)
        val editor = sharedPreferences.edit()
        editor.putString("CHILD_NAME", name)
        editor.apply() // Se guarda asíncronamente para no bloquear la app
        
        // Redirigir al Tablero de Selección
        startActivity(Intent(this, LoginActivity::class.java))
        finish()
    }
}
```

### B) Recuperando los datos en el Tablero de UI
En nuestra pantalla de inicio (`LoginActivity`), extraemos ese dato y reemplazamos el texto predeterminado ("Ariel") por el nombre real registrado, dándole vida al sistema:

```kotlin
// Dentro de LoginActivity.kt
val tvChildNameSelection = findViewById<TextView>(R.id.tvChildNameSelection)

// Leemos el nombre guardado. Si es la primera vez, el Fallback es "Ariel".
val sharedPreferences = getSharedPreferences("KidQuestPrefs", Context.MODE_PRIVATE)
val savedChildName = sharedPreferences.getString("CHILD_NAME", "Ariel")
        
// Actualizamos el wireframe dinámicamente
tvChildNameSelection.text = savedChildName
```
---
