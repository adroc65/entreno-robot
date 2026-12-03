# Entreno Robot TM

PWA para registrar por voz entrenamientos de tenis de mesa con robot (PongBot Nova S Pro).

## Uso
1. **Rutinas**: crea las rutinas igual que las configuras en el robot (golpe, desplazamiento, frecuencia y secuencia de bolas).
2. **Entrenar** → *Iniciar sesión* → escoge la rutina → *Activar micrófono*.
3. Comandos de voz:
   | Palabra | Acción |
   |---|---|
   | **inicio** | empieza la seguidilla (dice «empezamos») |
   | **dentro** / **fuera** / **red** | resultado de la bola actual |
   | **fallo** | el robot no tiró esa bola; se pasa a la siguiente de la secuencia sin contarla |
   | **fin** | cierra la seguidilla y da el resumen hablado |
4. Cambia de rutina en pantalla entre seguidillas. Al final, *Terminar y guardar sesión*.
5. **Historial**: detalle por sesión, progreso por rutina (incluye % por bola de la secuencia) y exportación `.md` para Obsidian.

## Notas
- Requiere Chrome en Android; el reconocimiento de voz usa internet.
- Usar con audífonos con micrófono.
- Los datos se guardan en el navegador del celular; usar *Ajustes → Exportar respaldo* de vez en cuando.

## Publicar en GitHub Pages
Sube estos archivos a la raíz del repo → *Settings → Pages → Deploy from branch (main / root)*. Abre la URL en Chrome del celular → menú ⋮ → *Agregar a pantalla principal*.
