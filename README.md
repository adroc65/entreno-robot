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

## Archivo de rutinas (.md)
En *Rutinas* → **Importar .md** / **Exportar .md**. Formato (una o varias rutinas por archivo, viñetas con `-` o `*`):

```
# Spin FH y BH:
- Robot ubicado en 8, Altura en 28.
- Bola al FH con Topspin en 2.5, fuerza 3, ubicación en +5, 1 bola.
- Bola al BH con Topspin en 2.5, fuerza 3, ubicación en -5, 1 bola.
- Se repite la secuencia.
```
Efecto: `con Topspin en 2.5`, `con Backspin en 3`, `sin efecto` (también entiende `con Spin en 2.5` sin tipo, y `corte` = Backspin).
Opcionales: `- Frecuencia: 40`, `- Golpe: Revés`, `- Desplazamiento: sí`, `- Nota: ...`, y una nota por bola entre paréntesis al final: `..., 2 bolas (corta).`
Máximo 5 bolas por set. Si se importa una rutina con un nombre que ya existe, se actualiza.

## Notas
- Requiere Chrome en Android; el reconocimiento de voz usa internet.
- Usar con audífonos con micrófono.
- Los datos se guardan en el navegador del celular; usar *Ajustes → Exportar respaldo* de vez en cuando.

## Publicar en GitHub Pages
Sube estos archivos a la raíz del repo → *Settings → Pages → Deploy from branch (main / root)*. Abre la URL en Chrome del celular → menú ⋮ → *Agregar a pantalla principal*.
