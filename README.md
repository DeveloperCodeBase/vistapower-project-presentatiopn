# ارائه وب (RTL) | VistaPower

این فولدر یک پرزنتیشن وب مبتنی بر `reveal.js` است (با فونت Vazirmatn، تایم‌لاین پایین صفحه و امکان نمایش دمو داخل خود ارائه).

## اجرا

```bash
cd /home/ubuntu/Desktop/vistapower-present/project
python3 -m http.server 4173 --directory .
```

سپس در مرورگر باز کنید:

`http://127.0.0.1:4173/`

## کلیدهای مهم

- جابجایی: `←` `→` یا `Space`
- نمای گرید: `Esc`
- Speaker Notes: کلید `S` (متن «دقیق برای خواندن» داخل هر اسلاید در Notes قرار دارد)
- راهنمای کلیدها: `?`

## شخصی‌سازی سریع

- لوگوی شرکت: `assets/logos/vista.svg`
- لوگوی کارفرما: `assets/logos/client.svg`
- تم/رنگ‌ها: `css/vista-portfolio-theme.css`
- منطق تایم‌لاین و Embed: `js/deck.js`

