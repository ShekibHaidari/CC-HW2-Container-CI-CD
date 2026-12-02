# پروژه درس رایانش ابری – تمرین دوم

## مشخصات 

- نام : احمد شکیب حیدری
- شماره دانشجویی: 40231445
- درس: رایانش ابری (Cloud Computing)
- نیم‌سال: پاییز ۱۴۰۵

---

## معرفی پروژه

این مخزن شامل سه بخش اصلی تمرین دوم درس رایانش ابری است:

۱. بخش اول: مفاهیم Docker، ساخت و بهینه‌سازی Image و مدیریت Cache.

۲. بخش دوم: پیاده‌سازی صف FIFO با Python، Docker Compose و Nginx.

۳. بخش سوم: پیاده‌سازی CI/CD با GitHub Actions و GitHub Pages.

---

# بخش اول: Docker و بهینه‌سازی Image

در این بخش ساخت و اجرای Docker Image، بهینه‌سازی Cache، کاهش حجم Image و انتشار در GHCR انجام شده است.

## مقایسه حجم Imageها

| نوع Image | حجم |
|---|---:|
| Full | 1.62 GB |
| Slim | 195 MB |

نسخه Slim از Python 3.12-slim استفاده می‌کند.

## ساخت و اجرای Image

```bash
cd part1
docker build -t cc-hello:full .
docker build -f Dockerfile.slim -t cc-hello:slim .
docker run --rm cc-hello:full
docker run --rm cc-hello:slim
Testing CI workflow on a non-main branch.
