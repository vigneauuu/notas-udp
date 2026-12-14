# Calculadora de notas UDP · 2026-2

[Abrir la calculadora](https://vigneauuu.github.io/notas-udp/)

Simula cuánto necesitas en el examen para aprobar o si puedes eximirte. Al editar una nota, la calculadora actualiza el promedio ponderado y muestra qué porcentaje del ramo ya tiene nota. Las casillas vacías quedan fuera del promedio parcial.

Incluye cinco ramos del segundo semestre de 2026 de la Universidad Diego Portales. Cada uno tiene sus propias ponderaciones y requisitos. Revisa el programa de tu sección antes de usar el resultado como referencia.

## Prueba con notas ficticias

1. Abre la calculadora en una ventana privada para conservar tus notas habituales. Elige **Arquitectura** e ingresa un 4,0 en cada una de las ocho evaluaciones de Arquitectura de Software.
2. La nota de presentación queda en 4,0 y necesitas un 4,0 en el examen para aprobar.
3. Prueba un 5,0 en el examen. La nota final sube a 4,3 porque la presentación pesa un 70 % y el examen un 30 %.

También puedes probar Criptografía y Seguridad en Redes, Educación Superior en Chile, Inteligencia Artificial y Tecnologías Inalámbricas.

## Guardar y compartir

La aplicación guarda los cambios en `localStorage` del navegador. **Copiar link** genera una copia de las notas de todos los ramos en el fragmento `#n=…` de la dirección. **Cualquier persona con el enlace puede leer esas notas.** Están codificadas sin cifrado.

Al abrir un enlace nuevo, sus datos pueden reemplazar los guardados en ese navegador. Para pasar cambios posteriores a otro dispositivo, vuelve a copiar el enlace.

## Ejecutar en local

Todo el HTML, CSS y JavaScript está en [`index.html`](index.html). Desde la carpeta del repositorio, ejecuta `python3 -m http.server 3000 --bind 127.0.0.1` y abre [localhost:3000](http://localhost:3000/).
