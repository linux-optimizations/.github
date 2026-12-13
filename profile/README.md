# Optimizaciones para Linux

Aplicaciones ligeras para sacar más partido a Linux, especialmente en equipos
modestos. Cada herramienta vive en su propio repositorio, con su instalador y
sus releases.

## Aplicaciones

| Aplicación | Qué hace | Estado |
| --- | --- | --- |
| [HyperMouse](https://github.com/linux-optimizations/hypermouse) | Sensibilidad, aceleración, polling rate y touchpad para ratones y touchpads en Linux. | Disponible · v0.1.0 |

### HyperMouse

Gestor de escritorio en Rust, sin Qt, GTK ni WebKit. Funciona con X11 y
Hyprland; en KDE/GNOME Wayland aplica al menos el polling rate mediante
libratbag.

```bash
curl -fsSL https://github.com/linux-optimizations/hypermouse/releases/latest/download/install.sh | sh
```

## Cómo está organizado

- Un repositorio por aplicación.
- Cada repositorio publica su propio `install.sh`, binario y checksum.
- Las releases se generan automáticamente al subir una etiqueta `v*`.

Más aplicaciones de optimización se irán añadiendo a esta organización.
