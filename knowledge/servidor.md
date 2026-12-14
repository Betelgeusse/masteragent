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

3. **Dar permisos de administrador al usuario**
   ```bash
   usermod -aG sudo master
   ```
   - `-aG` = *append* al grupo: la `-a` es crítica. Sin ella (`-G` solo), se reemplazan todos los grupos del usuario por `sudo`.
   - **Verificar:** `id master` debe mostrar `(sudo)` en la lista de grupos, p. ej. `groups=1000(master),27(sudo)`. Funciona de inmediato, desde root.
   - Para que `master` *use* sudo, el cambio aplica en su siguiente sesión: salir y volver a entrar. Ahí `sudo whoami` debe responder `root`.

4. **Cambiar al nuevo usuario**
   ```bash
   su - master
   ```
   - El `-` abre una sesión de login completa: carga el entorno de `master` (variables, `PATH`) y entra a su home (`/home/master`). Sin el guion se conserva el entorno de root.
   - Al ser sesión nueva, ya toma el grupo `sudo` del paso 3. Comprobar con `sudo whoami` → `root` (pide la contraseña de `master`).
   - `exit` regresa a root.

5. **Generar una llave SSH — en la computadora propia, no en el servidor**
   ```bash
   ssh-keygen -t ed25519 -C "My PC"
   ```
   - `-t ed25519`: tipo de llave moderno, corto y seguro (preferible a RSA).
   - `-C "My PC"`: solo es un comentario/etiqueta para reconocer de qué equipo es la llave en el servidor. No afecta la seguridad.
   - Pregunta dónde guardarla: Enter acepta la ruta por defecto (`~/.ssh/id_ed25519`).
   - **Si ya existe una llave ahí (p. ej. la de GitHub): responder `n` a `Overwrite (y/n)?`.** Sobrescribirla rompe el acceso a GitHub. Mejor crear una llave aparte por servidor:
     ```bash
     ssh-keygen -t ed25519 -C "My PC" -f ~/.ssh/id_ed25519_servidor
     ```
     Y en la PC, en `~/.ssh/config`, para entrar con `ssh miservidor` sin indicar la llave:
     ```
     Host miservidor
         HostName <IP-del-servidor>
         User master
         IdentityFile ~/.ssh/id_ed25519_servidor
     ```
     (Reusar la llave existente también es válido, porque la pública puede ir en varios sitios. Separarlas permite revocar una sin afectar la otra.)
   - Pregunta una *passphrase*: opcional, pero protege la llave si alguien obtiene el archivo.
   - Genera dos archivos: `id_ed25519` (**privada**, nunca sale de la computadora) e `id_ed25519.pub` (**pública**, es la que se copia al servidor).

6. **Preparar el servidor para recibir la llave**
   - En la PC, ver la llave pública a copiar (aquí se reusó la existente):
     ```bash
     cat ~/.ssh/id_ed25519.pub     # NUNCA el archivo sin .pub
     ```
     `ls ~/.ssh` lista las llaves disponibles; `ssh-keygen -lf ~/.ssh/id_ed25519.pub` da la huella para compararla con la de GitHub.
   - En el servidor, **como `master`** (no como root, o la carpeta queda en `/root`):
     ```bash
     mkdir -p ~/.ssh
     ```
     `-p` no da error si la carpeta ya existe.

7. **Autorizar la llave en el servidor**
   ```bash
   nano ~/.ssh/authorized_keys
   ```
   - Pegar lo que devolvió el `cat` del paso 6 en la PC: la línea **completa** de la `.pub` (`ssh-ed25519 AAAA... etiqueta`), en una sola línea. En la terminal se pega con `Ctrl+Shift+V` o clic derecho.
   - Guardar: `Ctrl+O`, Enter. Salir: `Ctrl+X`.
   - Una llave por línea; para autorizar otra PC, se agrega otra línea.

8. **Ajustar permisos de la carpeta y la llave**
   ```bash
   chmod 700 ~/.ssh
   chmod 600 ~/.ssh/authorized_keys
   ```
   - `700`: solo el dueño (`master`) puede entrar a la carpeta. `600`: solo el dueño puede leer/escribir el archivo.
   - **No es opcional:** si otros usuarios pueden leer o escribir estos archivos, SSH ignora la llave en silencio y vuelve a pedir contraseña (o rechaza la conexión).
   - Verificar con `ls -la ~/.ssh` → `drwx------` en la carpeta y `-rw-------` en `authorized_keys`, ambos con dueño `master`.
   - Si se crearon como root, corregir el dueño: `sudo chown -R master:master /home/master/.ssh`.

9. **Probar el acceso con llave (desde la PC)**
   ```bash
   ssh master@<IP-del-servidor>
   ```
   - Debe entrar **sin pedir la contraseña de `master`**. Si la llave tiene passphrase, pedirá esa (es local, no la del servidor).
   - Probarlo en una terminal nueva **sin cerrar la sesión abierta en el servidor**, para poder corregir si algo falla.
   - Si sigue pidiendo contraseña: `ssh -v master@<IP>` muestra qué llaves ofrece y por qué se rechazan. Causas típicas: permisos del paso 8, dueño root en `~/.ssh`, la línea pegada partida o incompleta, o se pegó la llave en `/root/.ssh` en lugar de `/home/master/.ssh`.

10. **Endurecer SSH con un archivo propio (drop-in)**
    ```bash
    sudo nano /etc/ssh/sshd_config.d/00-lockdown.conf
    ```
    - Mejor que editar `/etc/ssh/sshd_config` directamente: las actualizaciones del sistema no lo pisan y queda claro qué se cambió.
    - **Por qué `00-`:** en `sshd` gana el **primer** valor que se lee de cada opción, y los archivos de `sshd_config.d/` se leen en orden alfabético. Con `00-` se leen antes que otros como `50-cloud-init.conf`, que en muchos VPS trae `PasswordAuthentication yes` y anularía el bloqueo.
    - Contenido:
      ```
      PermitRootLogin no
      PasswordAuthentication no
      ```
      `PermitRootLogin no`: nadie entra directo como root (se entra como `master` y se usa `sudo`). `PasswordAuthentication no`: solo se entra con llave; los bots que prueban contraseñas no tienen nada que adivinar.
    - **Solo después de comprobar el paso 9**; si no, uno se queda fuera del servidor.
    - Revisar sintaxis antes de aplicar: `sudo sshd -t` (sin salida = bien). Ver la configuración efectiva: `sudo sshd -T | grep -Ei 'permitrootlogin|passwordauthentication'` → ambos en `no`.
    - **¿Y si se pierde la llave?** Se pierde el acceso *por SSH*, no el servidor:
      - La **consola web del proveedor** (VNC/Console/Recovery en el panel) es como un teclado conectado al servidor; no pasa por SSH, así que **la contraseña de `master` sí funciona ahí**. Desde ella se agrega una llave nueva a `authorized_keys`. Por eso esa contraseña se guarda aunque ya no se use para SSH.
      - Si también se olvidó la contraseña: modo rescate o reinicio de contraseña desde el panel del proveedor.
      - Prevenir: autorizar una segunda llave desde otro equipo, respaldar la privada (gestor de contraseñas o USB cifrado, con passphrase) y guardar la contraseña de `master`.
      - **Gestor de contraseñas:** buen lugar para respaldar la privada (cifrado, sincronizado). 1Password, Bitwarden y KeePassXC pueden además actuar como *agente SSH*: la llave no queda como archivo en disco y cada uso se autoriza desde el gestor. Requisitos: contraseña maestra fuerte + 2FA, y passphrase en la llave.
        - Ver la privada: `cat ~/.ssh/id_ed25519` (sin `.pub`). Guardar **completa**, de `-----BEGIN OPENSSH PRIVATE KEY-----` a `-----END OPENSSH PRIVATE KEY-----` inclusive. Mejor importar el archivo (Bitwarden/1Password tienen tipo "SSH key") que pasar por el portapapeles; si se copió, limpiar el portapapeles después.
        - ¿Tiene passphrase? `ssh-keygen -y -f ~/.ssh/id_ed25519` la pide si la tiene. Ponerle una sin cambiar la llave: `ssh-keygen -p -f ~/.ssh/id_ed25519` (y guardar la passphrase en el gestor).
        - **Qué guardar en la entrada del gestor:** privada + **passphrase** (sin ella el respaldo no sirve) + contraseña de `master` (para la consola web) + IP, usuario y proveedor. La pública es opcional: se regenera con `ssh-keygen -y -f ~/.ssh/id_ed25519 > ~/.ssh/id_ed25519.pub`, aunque guardarla no tiene riesgo y ahorra el paso.
      - Preferir **una llave por dispositivo** (una línea cada una en `authorized_keys`) en vez de copiar la misma privada a varios equipos: si se pierde uno, se borra su línea y los demás siguen funcionando.

11. **Aplicar los cambios de SSH**
    ```bash
    sudo sshd -t                  # primero: sin salida = sintaxis correcta
    sudo systemctl restart ssh
    ```
    - En Debian/Ubuntu el servicio se llama `ssh`; en Fedora/RHEL, `sshd`.
    - Confirmar la configuración efectiva:
      ```bash
      sudo sshd -T | grep -Ei 'permitrootlogin|passwordauthentication'
      ```
      Debe mostrar `permitrootlogin no` y `passwordauthentication no`. Si alguno dice `yes`, otro archivo de `/etc/ssh/sshd_config.d/` o `sshd_config` lo define antes: buscarlo con `sudo grep -ri passwordauthentication /etc/ssh/`.
    - Reiniciar no corta la sesión ya abierta: **mantenerla abierta** hasta comprobar, desde la PC en una terminal nueva:
      - `ssh master@<IP>` → entra con llave.
      - `ssh root@<IP>` → `Permission denied`.
    - Si algo falla, corregir desde la sesión abierta (o la consola web del proveedor) y reiniciar de nuevo.

12. **Firewall (ufw): ver el estado**
    ```bash
    sudo ufw status
    ```
    - En un servidor nuevo suele decir `Status: inactive`: no filtra nada.
    - Activo, lista las reglas (p. ej. `OpenSSH ALLOW Anywhere`). `sudo ufw status verbose` muestra además las políticas por defecto.

13. **Permitir SSH en el firewall — antes de activarlo**
    ```bash
    sudo ufw allow OpenSSH
    ```
    - Responde `Rules updated` y `Rules updated (v6)` (IPv4 e IPv6). Con el firewall inactivo, la regla queda guardada y entra en vigor al activarlo.
    - `OpenSSH` es un perfil de aplicación (puerto 22/tcp); `sudo ufw app list` muestra los disponibles. Si SSH se movió a otro puerto, permitir ese puerto: `sudo ufw allow 2222/tcp`.
    - **El orden es crítico:** activar ufw sin esta regla corta la conexión SSH y solo queda la consola web del proveedor.

14. **Abrir los puertos web (si el servidor sirve páginas o APIs)**
    ```bash
    sudo ufw allow 80/tcp       # HTTP
    sudo ufw allow 443/tcp      # HTTPS
    ```
    - El 80 hace falta aunque el sitio vaya por HTTPS: redirige `http://` a `https://` y lo usa Let's Encrypt para emitir y renovar certificados.
    - El 443 es el tráfico HTTPS (cifrado), por donde va el sitio real. Alternativa a las dos reglas: con Nginx instalado, `sudo ufw allow 'Nginx Full'` abre ambos.
    - Abrir solo lo que se usa: cada puerto abierto es superficie de ataque. Bases de datos (5432, 3306, 6379…) **no** se abren al público; se accede por túnel SSH o red privada.

15. **Activar el firewall**
    ```bash
    sudo ufw enable
    ```
    - Avisa `Command may disrupt existing ssh connections. Proceed with operation (y|n)?` → `y` (seguro porque OpenSSH ya está permitido, paso 13). Responde `Firewall is active and enabled on system startup`: queda activo también tras reiniciar.
    - Política por defecto: **bloquea todo lo entrante** salvo las reglas permitidas; deja salir todo lo saliente.
    - Verificar con `sudo ufw status`. Salida esperada:
      ```
      Status: active

      To                         Action      From
      --                         ------      ----
      OpenSSH                    ALLOW       Anywhere
      80/tcp                     ALLOW       Anywhere
      443/tcp                    ALLOW       Anywhere
      OpenSSH (v6)               ALLOW       Anywhere (v6)
      80/tcp (v6)                ALLOW       Anywhere (v6)
      443/tcp (v6)               ALLOW       Anywhere (v6)
      ```
    - Comprobar desde la PC, en terminal nueva y sin cerrar la sesión abierta, que `ssh master@<IP>` sigue entrando.
    - Gestión posterior: `sudo ufw status numbered` lista reglas con número; `sudo ufw delete <n>` borra una; `sudo ufw disable` apaga el firewall (emergencia).
    - **Ojo en VPS:** algunos proveedores tienen además un firewall en su panel (Cloud Firewall / Security Group). Si un puerto permitido en ufw no responde desde fuera, revisar también ese.

16. **fail2ban: bloquear IPs que insisten**
    ```bash
    sudo apt install fail2ban -y
    ```
    - Lee los logs (intentos fallidos de SSH, etc.) y banea temporalmente las IPs que fallan demasiado, añadiendo reglas al firewall. Con SSH solo por llave no pueden adivinar nada, pero corta el ruido de bots y protege otros servicios que se agreguen.
    - En Debian/Ubuntu viene con la *jail* `sshd` activada por defecto.
    - Asegurar que arranque ahora y en cada reinicio:
      ```bash
      sudo systemctl enable --now fail2ban
      ```
      `enable` = arrancar al iniciar el sistema; `--now` = además arrancarlo ya. Suele venir habilitado tras instalar, pero el comando no hace daño si ya lo está.
    - Verificar:
      ```bash
      sudo systemctl status fail2ban        # active (running)
      sudo fail2ban-client status sshd      # IPs fallidas y baneadas
      ```
      Campos de `status sshd`: `Currently failed` (IPs con fallos recientes), `Total failed` (fallos acumulados), `Currently banned` / `Total banned` (bloqueos) y `Banned IP list`. En un VPS público los números suben en horas: son bots. Si responde `Sorry but the jail 'sshd' does not exist`, la jail no está activa (ver nota de Debian abajo).
    - Configuración propia en `/etc/fail2ban/jail.local` (o `jail.d/*.local`), **nunca** en `jail.conf`: las actualizaciones lo sobrescriben.
    - **Debian 12+ sin rsyslog:** no existe `/var/log/auth.log` y fail2ban no arranca. Arreglo: en `jail.local`, bajo `[sshd]`, poner `backend = systemd` y reiniciar con `sudo systemctl restart fail2ban`.
    - Si uno mismo queda baneado: `sudo fail2ban-client set sshd unbanip <IP>` (desde la consola web del proveedor si no se puede entrar).

17. **Reiniciar y comprobar que todo sobrevive**
    ```bash
    sudo reboot
    ```
    - Aplica actualizaciones de kernel pendientes (del paso 1) y prueba que la configuración persiste. Si existe `/var/run/reboot-required`, el sistema pide reinicio.
    - La sesión SSH se corta; esperar 30–60 s y reconectar desde la PC con `ssh master@<IP>`. Si tarda más de un par de minutos, revisar la consola web del proveedor.
    - Tras reconectar, verificar:
      ```bash
      sudo ufw status                     # Status: active, mismas reglas
      sudo systemctl status fail2ban      # active (running)
      sudo sshd -T | grep -Ei 'permitrootlogin|passwordauthentication'   # ambos no
      ```

18. **Snapshot del servidor ya configurado (desde el panel del proveedor)**
    - Momento ideal: justo después de dejar la base lista (pasos 1–17). Si algo se rompe después, se restaura a este punto o se crean servidores nuevos a partir de él.
    - **Costo:** en la mayoría de proveedores (DigitalOcean, Hetzner, Vultr…) se cobra por GB almacenado al mes, según los **datos usados**, no el tamaño del disco: un disco de 50 GB con 3 GB ocupados genera un snapshot de unos 3 GB (a veces menos, por compresión). Verificar el precio y el criterio exacto en el proveedor: varía, y algunos usan snapshots incrementales o tarifas planas para backups automáticos.
    - Snapshot ≠ backup automático: el snapshot es manual y puntual; los backups automáticos (si el proveedor los ofrece) se cobran aparte, a menudo como % del precio del servidor.
    - Para un snapshot más consistente, apagar el servidor antes (`sudo poweroff`), sobre todo si hay bases de datos escribiendo.

19. **Apuntar un subdominio al servidor (DNS)**
    - En el panel del proveedor del dominio → Administrar → DNS: agregar un registro **A** con Nombre = solo el subdominio (`life`, no `life.dominio`) y Contenido = IP del servidor. TTL por defecto.
    - No tocar NS, SOA, MX ni TXT. Un subdominio por proyecto deja el dominio principal libre.
    - **Sin AAAA** para el subdominio salvo que la IPv6 sea del servidor (`ip -6 addr show scope global`): Let's Encrypt prueba IPv6 primero y, si apunta a otro lado, el certificado falla.
    - Comprobar desde la PC: `dig +short life.dominio` → IP del servidor (minutos, a veces hasta una hora).

20. **Instalar nginx (frente web de todos los proyectos)**
    ```bash
    sudo apt install nginx -y
    sudo systemctl status nginx      # active (running)
    ```
    - Queda habilitado al arrancar. Comprobar en el navegador `http://<subdominio>`: página "Welcome to nginx!" (80 ya abierto en ufw, paso 14).
    - Configuración por sitio: `/etc/nginx/sites-available/<sitio>` + enlace en `sites-enabled/`. Antes de recargar, siempre `sudo nginx -t`; aplicar con `sudo systemctl reload nginx` (no corta conexiones).

21. **Crear el sitio del proyecto en nginx (todavía sin HTTPS)**
    - Carpeta del proyecto, propiedad del usuario (así el deploy copia sin `sudo`), con versiones en `releases/` y un enlace `current` a la activa:
      ```bash
      sudo mkdir -p /srv/<proyecto>/web/releases/inicial
      sudo chown -R master:master /srv/<proyecto>
      echo '<h1><proyecto></h1>' > /srv/<proyecto>/web/releases/inicial/index.html
      ln -sfn /srv/<proyecto>/web/releases/inicial /srv/<proyecto>/web/current
      ```
    - Sitio en `/etc/nginx/sites-available/<subdominio>` (para una SPA como Angular, `try_files` manda toda ruta desconocida a `index.html`):
      ```nginx
      server {
          listen 80;
          listen [::]:80;
          server_name <subdominio>;

          root /srv/<proyecto>/web/current;
          index index.html;

          location / {
              try_files $uri $uri/ /index.html;
          }
      }
      ```
    - Activarlo y comprobar:
      ```bash
      sudo ln -s /etc/nginx/sites-available/<subdominio> /etc/nginx/sites-enabled/
      sudo nginx -t                     # syntax is ok / test is successful
      sudo systemctl reload nginx
      ```
      `http://<subdominio>` debe mostrar la página de prueba. "Not secure" es normal hasta el certificado (paso 22).
    - `server_name` debe coincidir con el subdominio: certbot lo busca ahí para instalar el certificado.
    - La página de prueba no estorba al primer deploy real: el deploy crea `releases/<fecha-sha>`, mueve `current` a esa carpeta (cambio atómico, sin tocar la config de nginx) y conserva solo las últimas versiones; `inicial` se borra con esa limpieza o a mano (`rm -r .../releases/inicial`).

22. **HTTPS con certbot (Let's Encrypt)**
    ```bash
    sudo apt install certbot python3-certbot-nginx -y
    sudo certbot --nginx -d <subdominio>
    ```
    - Pide un correo (avisos de vencimiento), aceptar términos (`Y`) y si compartir el correo con la EFF (opcional).
    - Valida el dominio por el puerto 80, obtiene el certificado y **edita solo el sitio** de nginx: agrega `listen 443 ssl`, las rutas del certificado y la redirección de http → https (líneas marcadas `# managed by Certbot`).
    - Renovación automática con un timer de systemd (certificados de 90 días, renueva a los ~60). Probarla: `sudo certbot renew --dry-run`. Ver certificados: `sudo certbot certificates`.
    - Comprobar: `https://<subdominio>` con candado, y `http://` redirige a `https://`.
    - Si falla la validación: el registro A no apunta aún al servidor, el 80 está cerrado (ufw o firewall del proveedor) o hay un AAAA que apunta a otro lado.

23. **Docker: usarlo sin `sudo`**
    ```bash
    sudo usermod -aG docker master
    exit                                # y volver a entrar por SSH
    docker ps                           # tabla (aunque vacía), sin permission denied
    ```
    - Igual que con `sudo` (paso 3): el grupo nuevo **solo aplica en una sesión nueva**. Si `docker ps` sigue con `permission denied` justo después del `usermod`, no falló: falta salir y entrar. `id` debe listar `docker`. Atajo sin salir: `newgrp docker` (solo en esa terminal).
    - Ojo: el grupo `docker` equivale a root (un contenedor puede montar `/`). Solo para el usuario administrador.
    - Docker publica puertos saltándose `ufw`: publicar servicios internos solo en `127.0.0.1` (`'127.0.0.1:3000:3000'`), nunca `'3000:3000'`.

## Dominio y correo
- Tener el dominio **no** da correo: da el control del DNS. El correo necesita un servicio aparte, y el registro **MX** dice quién recibe.
- `MX @ → <el propio dominio>` (lo que dejan algunos proveedores por defecto) manda el correo a la IP del registro A, o sea al VPS, que no tiene servidor de correo: no llega nada.
- Para que **una app envíe** correos (códigos, avisos) no hace falta buzón: un servicio transaccional (Brevo, Resend, etc.) verifica el dominio con registros TXT (SPF, DKIM) y da credenciales SMTP. Mejor entrega que un buzón común.
- Para **recibir** (buzón humano) se contrata correo (el del proveedor del dominio, Zoho, Google, etc.) y se cambia el MX a lo que indique.

## Ver qué pasa (logs) con Docker Compose
El equivalente de `pm2 logs <id> --lines 300`, en la carpeta del compose (p. ej. `/srv/<proyecto>/api`):
```bash
docker compose logs -f --tail 300 api      # en vivo; Ctrl+C sale (no detiene nada)
docker compose logs --since 1h api         # última hora
docker compose ps                          # estado y salud de cada servicio (≈ pm2 list)
docker compose restart api                 # reiniciar (≈ pm2 restart)
docker stats                               # CPU y memoria en vivo (≈ pm2 monit)
```
- Desde cualquier carpeta: `docker logs -f --tail 300 <contenedor>` (nombre en `docker ps`).
- nginx: `sudo tail -f /var/log/nginx/access.log /var/log/nginx/error.log`.
- Con rotación (`max-size`/`max-file` en el compose) solo se guardan los últimos archivos: lo viejo se pierde.

## Problemas comunes

- **La terminal SSH se congela tras un rato sin usarla.** No es el servidor: un router/NAT/firewall intermedio descarta la conexión inactiva sin avisar a ningún extremo. Solución en la PC, `~/.ssh/config`:
  ```
  Host *
      ServerAliveInterval 60
      ServerAliveCountMax 3
  ```
  - `ServerAliveInterval 60`: si no hubo tráfico en 60 s, la PC manda un mensaje mínimo por el canal cifrado y espera respuesta. Ese tráfico evita que los routers den la conexión por muerta.
  - `ServerAliveCountMax 3`: si 3 mensajes seguidos quedan sin respuesta, cierra la conexión (60 × 3 ≈ 3 min). Así no queda una terminal colgada para siempre.
  - Ajustar la tolerancia con `ServerAliveCountMax`, no con el intervalo: para ~10 min de tolerancia a cortes, `60` y `10`. Un intervalo grande (p. ej. `600`) deja de evitar el congelamiento, porque muchos routers descartan conexiones inactivas en 5 min o menos.
  - `Host *` va sin sangría; la sangría de las opciones es estética. Bloques específicos (`Host miservidor`) van **antes** de `Host *`, porque gana el primer valor encontrado.
  - Salir de una sesión ya congelada: Enter, luego `~.`.
  - Para trabajos largos, `tmux` en el servidor: sobreviven a la desconexión y se recuperan con `tmux attach`.
