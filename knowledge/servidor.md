# Establecer un servidor (Linux, Debian/Ubuntu)

Pasos que el autor siguió para dejar listo un servidor nuevo. Se va ampliando con cada servidor que se monta.

## Pasos

1. **Actualizar el sistema**
   ```bash
   sudo apt update && sudo apt upgrade -y
   ```
   - Ojo: `sudo` aplica solo al primer comando de la cadena. `sudo apt update && apt upgrade -y` falla en el segundo paso si no se es root; hay que repetir `sudo` (o trabajar como root).

2. **Crear un usuario propio (no trabajar como root)**
   ```bash
   adduser master        # con sudo delante si no se es root
   ```
   - Pide la contraseña dos veces.
   - Luego pregunta datos opcionales (Full Name, Room Number, Work Phone, Home Phone, Other): se dejan vacíos con Enter, no hacen falta.
   - Al final confirma con `Y`.
   - `adduser` (interactivo, crea el home y pide contraseña) es mejor que `useradd` (de bajo nivel, no hace nada de eso por defecto).
