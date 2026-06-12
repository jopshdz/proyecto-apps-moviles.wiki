# 📖 Módulo 6: Integración de SMS en Aplicaciones Android

La integración de servicios de SMS (*Short Message Service*) permite a una aplicación enviar y recibir mensajes de texto utilizando la red celular del dispositivo, sin depender de una conexión a internet. 

A continuación, se detallan los pasos técnicos y arquitectónicos para implementar esta funcionalidad en el entorno de Android.

---

## 1. Configuración de Permisos (`AndroidManifest.xml`)

Para interactuar con el hardware de telefonía, Android requiere que declaremos los permisos correspondientes en el archivo de manifiesto de la aplicación. A partir de Android 6.0 (API 23), estos permisos también deben solicitarse en tiempo de ejecución.

```xml
<!-- Permiso necesario para enviar mensajes SMS -->
<uses-permission android:name="android.permission.SEND_SMS" />

<!-- Permisos necesarios para recibir y leer la bandeja de SMS -->
<uses-permission android:name="android.permission.RECEIVE_SMS" />
<uses-permission android:name="android.permission.READ_SMS" />
```

---

## 2. Envío de SMS (`SmsManager`)

Para el desarrollo de la función de envío, Android proporciona la API nativa `SmsManager`. Esta clase nos permite despachar el mensaje directamente a través de la red celular sin necesidad de abrir la aplicación de mensajes nativa del teléfono.

```java
// Obtener la instancia por defecto del administrador de SMS
SmsManager smsManager = SmsManager.getDefault();

// Definir el número de destino y el contenido del mensaje
String numeroTelefono = "+1234567890";
String mensaje = "¡Hola! Este es un mensaje de prueba desde nuestra app.";

// Ejecutar el envío (los parámetros null son para PendingIntents de entrega/envío)
smsManager.sendTextMessage(numeroTelefono, null, mensaje, null, null);
```

---

## 3. Recepción de SMS (`BroadcastReceiver`)

Para "escuchar" cuándo llega un SMS nuevo incluso si la aplicación está en segundo plano, la arquitectura requiere implementar un `BroadcastReceiver`. Este componente intercepta el mensaje entrante para que podamos guardarlo en nuestra base de datos.

```java
public class SmsReceiver extends BroadcastReceiver {
    @Override
    public void onReceive(Context context, Intent intent) {
        // Verificar que la acción corresponda a la recepción de un SMS
        if (intent.getAction().equals("android.provider.Telephony.SMS_RECEIVED")) {
            Bundle bundle = intent.getExtras();
            if (bundle != null) {
                // Los SMS se reciben en formato PDU (Protocol Data Unit)
                Object[] pdus = (Object[]) bundle.get("pdus");
                
                // Aquí iría la lógica para decodificar el PDU y guardarlo en SQLite
                // persistirMensajeEnBaseDeDatos(pdus);
            }
        }
    }
}
```

Para que este *Receiver* funcione, debe ser declarado en el `AndroidManifest.xml` vinculándolo a la acción correspondiente:

```xml
<receiver android:name=".SmsReceiver" android:exported="true">
    <intent-filter>
        <action android:name="android.provider.Telephony.SMS_RECEIVED" />
    </intent-filter>
</receiver>
```

---

## 4. Consideraciones de Diseño y UI/UX

La implementación de SMS afecta directamente la experiencia del usuario. El diseño de la interfaz debe restringir la entrada de texto y advertir sobre posibles cobros por parte de las compañías telefónicas.

Para limitar la longitud del mensaje a **160 caracteres** (límite estándar de un SMS), aplicamos la restricción directamente en el diseño XML de la interfaz:

```xml
<!-- Campo de texto en la UI con límite estricto de caracteres -->
<EditText android:hint="Escribe tu mensaje (Máx. 160 caracteres)" android:id="@+id/etMensajeSms" android:inputType="textMultiLine" android:layout_height="wrap_content" android:layout_width="match_parent" android:maxLength="160"/>
```

Para prevenir envíos accidentales que generen cobros en la factura del usuario, se debe diseñar una alerta modal de confirmación en el código:

```java
// Crear una alerta de confirmación antes de llamar a SmsManager
new AlertDialog.Builder(context)
    .setTitle("Aviso de cobro")
    .setMessage("El envío de este SMS utiliza tu red celular y puede generar cargos adicionales. ¿Deseas continuar?")
    .setPositiveButton("Enviar SMS", (dialog, which) -> {
        // Llamar aquí al método de envío (SmsManager)
    })
    .setNegativeButton("Cancelar", null)
    .show();
```