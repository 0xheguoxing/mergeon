# gpui-pre-windows 0.3.7 con un cambio

> **Licencia (Apache-2.0):** Este directorio es una copia modificada de `gpui-pre-windows 0.3.7`
> (Zed Industries, Inc., Apache License 2.0, ver `LICENSE-APACHE`). La modificación introducida
> por los colaboradores de Mergeon también se publica bajo **Apache-2.0** para mantener
> compatibilidad total con upstream Zed.

Copia completa del crate `gpui-pre-windows 0.3.7` (crates.io), enlazada desde
`[patch.crates-io]` en `native/Cargo.toml` (igual que `vendor/gpui-pre`).

Cambio: el run de glifos que DirectWrite sirve en
`TextRenderer_Impl::DrawGlyphRun` (`src/direct_write.rs`) se empareja con la
**cara exacta que hizo el shaping**, en vez de re-resolver la familia por
nombre (`font_face_to_font` → `select_and_cache_font`). Re-resolver elegía
otra cara cuando la familia de un font de respaldo existe también en la
colección embebida con otra versión: con «Source Han Sans SC» embebida (2.005R)
y «思源黑体» (SC/CN) instaladas en el sistema, los glifos CJK salían sustituidos
por otros hanzi (índices de una fuente con contornos de otra). El nuevo
`DirectWriteState::cache_font_from_face` construye la `FontInfo` desde la propia
cara del run y solo la guarda en `font_info_cache` (por clave de puntero de la
cara), sin tocar `font_to_font_id`, así que la resolución por nombre de la app
sigue funcionando igual.

Para probarlo: `cargo run -p mergeon` con un repositorio cuyo historial tenga
mensajes en chino y la fuente «思源黑体» instalada en el sistema (versión
distinta de la embebida). Al subir de versión de gpui-pre-windows hay que
volver a aplicar el parche o quitarlo si llega a upstream.
