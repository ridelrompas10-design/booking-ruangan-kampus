# Booking Ruangan Kampus

## Cara Menjalankan

1. Clone repo
   git clone https://github.com/USERNAME/booking-ruangan-kampus.git

2. Masuk folder
   cd booking-ruangan-kampus

3. Install dependency
   composer install

4. Setup env
   cp .env.example .env
   php artisan key:generate

5. Setup database
   php artisan migrate

6. Jalankan
   php artisan serve
