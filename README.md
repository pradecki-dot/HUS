# hus-bikes.com

Strona motocykli elektrycznych dla dzieci HUS.  
Website of HUS electric kids' motorcycles.

Języki / Languages: polski (domyślny, katalog główny), English (`/en/`), Deutsch (`/de/`), Français (`/fr/`), 中文 (`/zh/`).

Wdrożenie obsługuje OVH z gałęzi `main`.  
Deployment is handled by OVH from the `main` branch.

Przekierowanie na https w `.htaccess` jest wyłączone (zakomentowane), dopóki hus-bikes.com nie ma certyfikatu SSL.

## Podgląd lokalny / Local preview

```bash
python3 -m http.server 8101 --bind 127.0.0.1
```

Adres: `http://127.0.0.1:8101/`
