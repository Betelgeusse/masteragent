# Establecer un servidor (Linux, Debian/Ubuntu)

Pasos que el autor siguió para dejar listo un servidor nuevo. Se va ampliando con cada servidor que se monta.

## Pasos

1. **Actualizar el sistema**
   ```bash
   sudo apt update && sudo apt upgrade -y
   ```
   - Ojo: `sudo` aplica solo al primer comando de la cadena. `sudo apt update && apt upgrade -y` falla en el segundo paso si no se es root; hay que repetir `sudo` (o trabajar como root).
