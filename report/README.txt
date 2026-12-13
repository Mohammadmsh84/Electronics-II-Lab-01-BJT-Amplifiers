راهنمای کامپایل گزارش آزمایش اول

فایل اصلی: Lab1-final.tex
موتور کامپایل: XeLaTeX

پوشه‌های assets و fonts باید کنار فایل اصلی باقی بمانند.
پس از خارج کردن تمام محتویات ZIP، فایل اصلی را با XeLaTeX دو بار کامپایل کنید:

xelatex -interaction=nonstopmode Lab1-final.tex
xelatex -interaction=nonstopmode Lab1-final.tex

یک توزیع معمول TeX Live یا MiKTeX با بسته‌های xepersian، bidi و fontspec کافی است.
تصاویر عملی، شماتیک‌ها، تصاویر شبیه‌سازی و فونت‌های مورد استفاده در این بسته قرار دارند.
