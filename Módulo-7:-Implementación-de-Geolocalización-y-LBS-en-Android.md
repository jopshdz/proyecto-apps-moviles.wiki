# 📍 Módulo 7: Implementación de Geolocalización y LBS en Android

Los Servicios Basados en la Localización (LBS) permiten a las aplicaciones interactuar con el entorno físico del usuario. En Android, la forma más eficiente y recomendada de obtener la ubicación es utilizando la API de **Ubicación Combinada** (*Fused Location Provider*) de los Servicios de Google Play, la cual gestiona automáticamente el uso de GPS, Wi-Fi y redes móviles para optimizar la precisión y el consumo de batería.

A continuación, se detallan los pasos técnicos para implementar la geolocalización básica en una app.

---

## 1. Configuración de Permisos (`AndroidManifest.xml`)

Para acceder a la ubicación del dispositivo, Android requiere la declaración de permisos específicos según el nivel de precisión deseado. 

* `ACCESS_COARSE_LOCATION`: Precisión aproximada (basada en Wi-Fi y redes móviles).
* `ACCESS_FINE_LOCATION`: Precisión exacta (utiliza el chip GPS).

> **⚠️ Importante:** A partir de Android 6.0 (API 23), estos permisos se consideran **peligrosos**, por lo que también deben solicitarse en tiempo de ejecución mediante un cuadro de diálogo al usuario.

```xml
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />

<uses-permission android:name="android.permission.ACCESS_BACKGROUND_LOCATION" />
```

---

## 2. Dependencias de Google Play Services (`build.gradle`)

Para utilizar el *Fused Location Provider*, debes incluir la librería de servicios de ubicación de Google en el archivo `build.gradle` (a nivel de módulo/app).

```groovy
dependencies {
    // Reemplaza con la versión estable más reciente
    implementation 'com.google.android.gms:play-services-location:21.0.1' 
}
```

---

## 3. Obtener la Ubicación Actual (Código Kotlin)

Una vez concedidos los permisos por parte del usuario, se puede instanciar el cliente de ubicación para obtener las coordenadas geográficas (Latitud y Longitud). El siguiente código muestra cómo obtener la última ubicación conocida, lo cual es rápido y consume poca batería.

```kotlin
import android.Manifest
import android.content.pm.PackageManager
import android.location.Location
import androidx.core.app.ActivityCompat
import com.google.android.gms.location.FusedLocationProviderClient
import com.google.android.gms.location.LocationServices

class UbicacionActivity : AppCompatActivity() {

    private lateinit var fusedLocationClient: FusedLocationProviderClient

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        
        // Inicializar el cliente de ubicación combinada
        fusedLocationClient = LocationServices.getFusedLocationProviderClient(this)

        obtenerUbicacion()
    }

    private fun obtenerUbicacion() {
        // 1. Validar que los permisos hayan sido otorgados previamente
        if (ActivityCompat.checkSelfPermission(this, Manifest.permission.ACCESS_FINE_LOCATION) != PackageManager.PERMISSION_GRANTED) {
            // Aquí se debe agregar la lógica para solicitar el permiso al usuario
            return
        }

        // 2. Solicitar la última ubicación conocida
        fusedLocationClient.lastLocation
            .addOnSuccessListener { location: Location? ->
                if (location != null) {
                    val latitud = location.latitude
                    val longitud = location.longitude
                    
                    // Lógica de negocio (Ej. Guardar en BD, mostrar en mapa, etc.)
                    println("Ubicación actual: Lat $latitud, Lon $longitud")
                } else {
                    println("No se pudo obtener la ubicación.")
                }
            }
    }
}
```

---

## 4. Consideraciones de Diseño UI/UX y Arquitectura

Integrar el hardware GPS afecta drásticamente el rendimiento del dispositivo. En el diseño de la aplicación se deben considerar los siguientes factores:

* 🔋 **Consumo de Batería:** Solicitar actualizaciones de ubicación en tiempo real drena rápidamente la batería. Se debe preferir usar `lastLocation` cuando sea posible, o configurar intervalos de actualización moderados.
* 🔒 **Transparencia (UX):** Los usuarios son muy celosos con su privacidad. La interfaz de usuario debe explicar claramente **por qué** la aplicación necesita saber su ubicación antes de disparar la solicitud de permiso del sistema.
* 🌐 **Manejo de Errores (Offline):** La aplicación debe estar diseñada para no "romperse" si el usuario niega el permiso o si el dispositivo se encuentra en un área sin cobertura satelital o de red. Se deben ofrecer alternativas manuales (ej. ingresar una dirección por teclado).