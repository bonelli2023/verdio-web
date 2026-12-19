# Descargas de Verdio desde la web

GitHub cuenta las descargas de cada versión y el contador vuelve a 0 al subir otra.

| Versión | En la web | Descargas |
|---|---|---|
| 1.15.51 | 4–6 nov 2026 | 7 (incluye pruebas propias) |
| 1.15.55 | 6–10 nov 2026 | 15 |
| 1.15.56 | 10 nov 2026 (5:25–5:55 am) | 0 |
| 1.15.57 | 10 nov 2026 (5:55–6:10 am) | 0 |
| 1.15.58 | 10 nov 2026 (6:10–6:35 am) | 0 |
| 1.15.59 | 10 nov 2026 (6:35–7:00 am) | 0 |
| 1.15.60 | 10 nov 2026 (7:00–7:40 am) | 0 |
| 1.15.61 | 10 nov 2026 (7:40–7:50 am) | 0 |

**10 nov 2026, 7:50 am:** la web vuelve a la **1.15.55 (estable)**. Desde hoy la web solo tiene versiones que pasaron un turno completo en la calle; las versiones de prueba van solo al teléfono de Bonelli.
| 1.15.55 (otra vez) | 10 nov 2026 (7:50 am – 9:10 pm) | 1 |

**10 nov 2026, 9:10 pm:** la web pasa a la **1.15.62** después de un turno de Bonelli con ella ("parece estable").
| 1.15.62 | 10 nov 2026 (9:10 pm) – 12 nov 2026 (3:15 pm) | 0 |

**12 nov 2026, 3:15 pm:** la web pasa a la **1.15.66** después de un turno de Bonelli sin contratiempos.
| 1.15.66 | 12 nov 2026 (3:15 pm) – 2 dic 2026 (9:20 am) | 2 |

**2 dic 2026, 9:20 am:** la web pasa a la **2.4.11** (serie 2.x: dashboard nuevo, taxímetro, arreglos de lectura de Lyft y de esquinas). Bonelli la probó en la calle y dice que es estable.

**VirusTotal (2.4.11, 2 dic 2026):** 0/42 → https://www.virustotal.com/gui/file/764ab253130628aad26b453a61e611d019c424c1c22ba4ee6734710160790be2
| 2.4.11 | 2 dic 2026 (9:20 am) – 19 dic 2026 (5:50 am) | 19 |

**19 dic 2026, 5:50 am:** la web pasa a la **2.4.31** (Bonelli: "actualiza la web y Google Play a la última versión"). Probada en el laboratorio y en la calle del 18 dic (Disney) y en la pantalla de Probar el 19 dic (modo regreso y modo casa: rojo, verde y amarillo). Trae: regreso que solo cobra la diferencia en modo regreso/casa, millas por calle (OSRM), aeropuerto MCO por aerolínea, destinos mal ubicados descartados, $/h con centavos cerca de la meta.

**VirusTotal 2.4.31 (19 dic 2026, 7:23 am):** 0 de 65 antivirus encontraron algo. https://www.virustotal.com/gui/file/03e71ea4b8cf2684b6a0fe1228ae0d0de7a3c922fa6d7d6b74c8221cec0ab950 (SHA-256 igual al APK de la web).

**Cambio de cómo se descarga (19 dic 2026):** GitHub ya no deja cambiar el archivo del "release" desde las sesiones de Claude. Bonelli eligió que el botón baje el archivo directo de la web: **https://verdiodriver.com/apk/Verdio.apk** (archivo `apk/Verdio.apk` del repositorio). Desde la 2.4.31 las descargas se cuentan con **GoatCounter** (clics en "descarga-apk" en verdiodriver.goatcounter.com), no con el contador de GitHub. El release viejo (2.4.11, 19 descargas) queda como está.

⚠️ Cada vez que cambie el APK de la web: subir el nuevo a VirusTotal y cambiar ese enlace en index.html (sección "¿Es segura?", nota bajo el botón y la pregunta del aviso de Android).
