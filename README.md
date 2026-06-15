## Opis
Projekt uruchamia mikroserwis do analizy plików FASTQ za pomocą FastQC
i wyświetlania wyników przez NGINX
## Struktura projektu
- `Dockerfile` — obraz FastQC zbudowany od podstaw
- `docker-compose.yml` — konfiguracja dwóch kontenerów
- `nginx.conf` — konfiguracja serwera NGINX
- `input/` — katalog z plikiem FASTQ
## Uruchomienie
1. Umieścić plik FASTQ w katalogu input/
2. Uruchomić projekt:
\`\`\`bash
docker compose up --build
\`\`\`
3. Otworzyć przeglądarkę: http://localhost:8080
## Kontenery
- **fastqc_container** — analizuje plik FASTQ i zapisuje wyniki w wolumenie
- **nginx_container** — hostuje wyniki pod adresem http://localhost:8080
## Sieć
Oba kontenery działają w sieci `fastqc_network` typu bridge.
## Wolumeny
`fastqc_results` — trwały wolumen przechowujący wyniki analizy FastQC
