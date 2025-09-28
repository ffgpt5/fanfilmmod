# fanfilmmod – Kodi repo (GitHub Pages ready)

**Struktura gotowa do wrzucenia na GitHub Pages:**

```
addons.xml
addons.xml.md5
zips19/
  plugin.video.fanfilm/
    plugin.video.fanfilm-2025.08.17.zip
  script.module.ptw/
    script.module.ptw-2025.08.17.zip
  repository.ffgpt5/
    repository.ffgpt5-1.0.0.zip
```

## Jak użyć
1. Wgraj całą zawartość tego folderu do repozytorium GitHub: `ffgpt5/fanfilmmod` (katalog główny).
2. W repo ustaw **Settings → Pages → Deploy from a branch**: `main` + root (`/`).
3. W Kodi zainstaluj ZIP: `zips19/repository.ffgpt5/repository.ffgpt5-1.0.0.zip`.
4. Potem: **Zainstaluj z repozytorium → FFgpt5 Repository → Wtyczki wideo → FanFilm**.
5. Aktualizacje: podmień ZIP-y, zregeneruj `addons.xml` i `addons.xml.md5` (tu już są wygenerowane).

> URL-e w repozytorium:  
> - info: https://ffgpt5.github.io/fanfilmmod/addons.xml  
> - checksum: https://ffgpt5.github.io/fanfilmmod/addons.xml.md5  
> - datadir: https://ffgpt5.github.io/fanfilmmod/zips19/
