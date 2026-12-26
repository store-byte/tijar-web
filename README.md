# TIJAR - الموقع الرسمي
## التشغيل (Node 24 LTS)
npm install
npm run dev      # http://localhost:4321
npm run build    # الناتج في dist/
## النشر على Cloudflare Pages
ارفع المشروع إلى GitHub، ثم في Cloudflare: Workers & Pages > Pages > Connect to Git
Build command: npm run build | Output directory: dist
## خريطة الموقع (لكل من /ar/ و /fr/)
/ (جاهزة)، discover, inventory, sales, contacts, debts, invoices, reports, offline,
pricing, about, contact, privacy, terms، وصفحة 404 (جاهزة)
## الهيكل
src/i18n (النصوص) · src/layouts · src/components · src/pages · src/styles · public
