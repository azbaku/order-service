# Order Service — Tələblər

## Rollar
- ADMIN: məhsul və kateqoriyaları idarə edir
- CUSTOMER: məhsullara baxır, sifariş verir

## İstifadəçi hekayələri
1. ADMIN olaraq məhsul əlavə etmək, dəyişmək və silmək istəyirəm.
2. CUSTOMER olaraq məhsulları kateqoriya, qiymət və adına görə axtarmaq istəyirəm.
3. CUSTOMER olaraq bir neçə məhsuldan ibarət sifariş vermək istəyirəm.
4. Sifariş veriləndə stok azalmalıdır. Stok çatmırsa, sifariş rədd edilməlidir.
5. CUSTOMER olaraq yalnız öz sifarişlərimi görmək istəyirəm.
6. Sifariş ləğv ediləndə stok geri qayıtmalıdır.

## Qaydalar
- Məhsul kodu (SKU) unikaldır, formatı: ABC-1234
- Qiymət 0-dan böyükdür, stok mənfi ola bilməz
- Sifarişin məbləği sifariş anındakı qiymətlə hesablanır