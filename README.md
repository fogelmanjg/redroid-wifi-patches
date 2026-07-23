# redroid-wifi-patches

Patches AOSP para lograr WiFi real (IP + DNS válidos, sin que Android detecte
`TRANSPORT_ETHERNET`) en una imagen redroid Android 15 corriendo dentro de
Docker. Contexto completo, decisiones y bugs encontrados en el camino:
memoria de Claude, proyecto `project_redroid_fake_wifi`.

Estos 3 componentes son demasiado grandes (AOSP stock) para forkear enteros
solo por un puñado de archivos tocados, así que se guardan acá como diffs.
Los repos device-específicos (mucho más chicos, genuinamente "propios") sí
están forkeados completos: [device_redroid](https://github.com/fogelmanjg/device_redroid/tree/jg-redroid-wifi)
y [device_redroid-prebuilts](https://github.com/fogelmanjg/device_redroid-prebuilts/tree/jg-redroid-wifi).

## Versión base

Todos los patches aplican sobre **android-15.0.0_r36** (tag `android-15.0.0_r36`
en `packages/modules/Wifi`; commit `41b15dea2cb77b9fa9ab5d40ac06d3e685c30771`
en `packages/modules/Connectivity` y `frameworks/base`).

## Cómo aplicar

Desde la raíz del árbol AOSP (`repo sync`-eado a la versión de arriba):

```bash
cd packages/modules/Wifi && git apply /path/to/Wifi.patch
cd ../Connectivity && git apply /path/to/Connectivity.patch
cd ../../../frameworks/base && git apply /path/to/frameworks-base.patch
```

## Qué hace cada uno

- **Wifi.patch**: el HAL de WiFi falso completo.
  - `SupplicantStaIfaceHalHidlImplExt.java` (nuevo): dispara los callbacks del
    supplicant a mano (ASSOCIATING→ASSOCIATED→COMPLETED) sin ningún binario
    real, al estilo MuMu Player. Inyecta IP estática + DNS reales leyendo
    `/data/local/tmp/.jg-netinfo` (lo escribe el daemon nativo, ver
    `device_redroid-prebuilts`/`jg_netfix.sh`), y los escribe directo al
    store interno de `WifiConfigManager` (ver por qué en `WifiConfigManager.java`
    abajo).
  - `SupplicantStaIfaceHalHidlImpl.java`: stubea todo lo que dependería de un
    HAL/binario real (`setupIface`, `startDaemon`, etc.), delega a la clase Ext.
  - `WifiConfigManager.java`: agrega `jgSetStaticIpConfiguration()` — mutación
    directa del objeto interno real, evitando la copia defensiva que devuelve
    `getConfiguredNetwork()` (por eso el DNS nunca se aplicaba con un enfoque
    más "normal" de mutar el `WifiConfiguration` que llega al HAL).
  - `ClientModeImpl.java`: `hasConnectionRequests()` siempre `true` (nuestro
    contenedor ya tiene `eth0` real, nada pide WiFi específicamente); y
    `unwantedNetwork()` no-op para que la conexión no se caiga sola por
    inactividad (`CMD_UNWANTED_NETWORK`).

- **Connectivity.patch**: `config_ethernet_iface_regex` vacío en
  `ServiceConnectivityResources` (módulo `com.android.tethering`) — sin esto,
  `EthernetTracker` sigue viendo `eth0` como Ethernet real pese al patch de
  `frameworks/base` (este módulo tiene prioridad y lo pisa).

- **frameworks-base.patch**: mismo fix (`config_ethernet_iface_regex` vacío)
  en la copia base de `frameworks/base/core/res` — necesario en paralelo al de
  Connectivity, no alcanza con uno solo de los dos.

## Bug crítico ya resuelto (no repetir)

La primera versión de esto invocaba `su -c "..."` desde `system_server` para
hacer el intercambio de interfaz. Rompía la resolución del HAL de gráficos
del sistema entero (`gralloc-mapper is missing`) - causado por el mecanismo
de ocultamiento de Magisk filtrando remontajes al namespace de `system_server`.
La solución final (ver `jg_netfix.sh` en `device_redroid-prebuilts`) corre
como daemon root nativo vía `init.rc`, sin Magisk ni `su` en ningún punto.
