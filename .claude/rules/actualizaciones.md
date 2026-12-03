# Política de actualizaciones (global, v1 2026-12-03)

Regla de Max para todo repo, contenedor y servicio: **mejor pecar de paranoico y arreglar lo que rompa una actualización que dejarla desatendida.**

- **Siempre a la última versión estable.** Nada de fijar versiones: ni `==`/`=` exactos en dependencias, ni tags de imagen concretos, ni versiones congeladas de herramientas. Usa rangos abiertos (`>=`) con lockfile, y deja que el bot mueva el lockfile. Una Action fijada por SHA solo vale si Dependabot la mueve.
- **Excepciones solo temporales y escritas** en la sección «Excepciones» de este archivo, con motivo y fecha de fin. Al vencer, se quitan o se renuevan con un motivo nuevo.
- **Todo entra con actualización automática:** dependencias, librerías, GitHub Actions, imágenes base de Docker y servicios de compose. Dependabot (`.github/dependabot.yml`) revisa a diario y `dependabot-automerge.yml` fusiona cuando el resto de la CI pasa. Si añades un ecosistema nuevo (npm, cargo, uv, Docker…), añádelo también a `dependabot.yml` en el mismo commit.
- **Si una actualización rompe algo, se arregla hacia delante** (adaptar el código o los tests). Volver a la versión anterior solo como excepción con fecha.
- **Plazos cuando algo no tenga bot:** 48 h si es un fallo explotado o un aviso criptográfico, 7 días si está expuesto a internet y 30 días para el resto.
- **Criptografía post-cuántica:** usa PQ o híbrido (ML-KEM, ML-DSA, TLS 1.3 con X25519MLKEM768) donde exista, y no añadas RSA/ECC nuevos si hay alternativa.
- **Vigilancia:** todo servicio desplegado tiene un monitor en Uptime Kuma, para enterarse de lo que rompa una actualización.
