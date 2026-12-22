# Centinela — Distribuciones Oficiales

Repositorio oficial de distribución de **Centinela** (plataforma de monitoreo de red).  
Aquí se publican exclusivamente los instaladores compilados para **Windows** y **Linux** en la sección de [**Releases**](../../releases/latest).

---

## Instalación Rápida

### Windows (10 / 11 / Server)
1. Descarga **`Centinela_Setup.exe`** desde el último Release.
2. Ejecútalo como Administrador y sigue el asistente.
3. Al finalizar, abre `http://localhost:8000/` en tu navegador.

### Linux (Ubuntu / Debian / RHEL / Rocky / AlmaLinux / Fedora / Arch)
1. Descarga e instala la última versión desde la terminal:
   ```bash
   curl -fL https://github.com/Taktika-SA/CentinelaRelease/releases/latest/download/Centinela_Install_Linux.run -o Centinela_Install.run
   chmod +x Centinela_Install.run
   sudo ./Centinela_Install.run
   ```
2. Confirma o personaliza los puertos (`8000` web, `8080` actualizador, `5433` base de datos).
3. Al finalizar, accede desde tu navegador a `http://<IP_DEL_SERVIDOR>:8000/`.

---

## Administración en Linux (CLI)

Una vez instalado, puedes administrar Centinela directamente con el comando `centinela`:

```bash
# Ver ayuda y comandos disponibles
centinela --help

# Ver estado de servicios, puertos y configuración actual
centinela --status

# Cambiar puertos o visibilidad (reinicia automáticamente con progreso en vivo)
sudo centinela --port 8085
sudo centinela --updater-port 8090
sudo centinela --db-port 5434
sudo centinela --host red        # 'local' (127.0.0.1) o 'red' (0.0.0.0)
sudo centinela --threads 32      # Hilos web (16-256)
sudo centinela --motor on        # Activar/desactivar motor ICMP (on/off)

# Reiniciar servicios o restaurar configuración por defecto
sudo centinela --restart
sudo centinela --reset-config

# Desinstalar Centinela
sudo centinela-uninstall
```


## Versionado y Actualizaciones

- Tanto **Windows** como **Linux** se actualizan desde la consola web (**Configuración → Consola → Buscar Actualización**).
- Cada Release incluye:
  - `Centinela_Setup.exe` — Instalador para Windows
  - `Centinela_Install_Linux.run` — Instalador universal para Linux

---

## Soporte y Licenciamiento
Para solicitar una licencia de activación o asistencia técnica, comunícate a través de:
- **Web:** [**Taktika**](https://taktika.com.ec/)
---
## Derechos Reservados
© 2026 **Taktika / Centinela**. Todos los derechos reservados.  
Este software y sus binarios compilados son propiedad exclusiva de **Taktika**. Queda prohibida su reproducción, redistribución, descompilación o ingeniería inversa sin autorización previa por escrito.
  
