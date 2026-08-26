# 👨‍💻 دليل المطور - Developer Guide

دليل شامل للمطورين الذين يرغبون في تطوير أو تخصيص المتجر.

## 🏗️ بنية المشروع

```
├── src/
│   ├── app/                      # Next.js App Router
│   │   ├── page.tsx             # الصفحة الرئيسية
│   │   ├── layout.tsx           # Layout رئيسي
│   │   ├── globals.css          # أنماط عامة
│   │   ├── admin/               # لوحة التحكم
│   │   │   ├── page.tsx         # لوحة التحكم الرئيسية
│   │   │   ├── categories/      # إدارة الأقسام
│   │   │   ├── products/        # إدارة المنتجات
│   │   │   ├── orders/          # إدارة الطلبات
│   │   │   └── settings/        # الإعدادات
│   │   ├── category/[id]/       # صفحة القسم
│   │   ├── product/[id]/        # صفحة المنتج
│   │   ├── contact/             # صفحة الاتصال
│   │   └── api/                 # API Routes
│   │       └── health/          # Health check
│   └── db/
│       ├── index.ts             # اتصال قاعدة البيانات
│       └── schema.ts            # مخطط قاعدة البيانات
├── scripts/
│   └── seed.ts                  # بيانات تجريبية
└── public/                      # ملفات ثابتة
```

## 🔧 التقنيات المستخدمة

### Frontend
- **Next.js 16** - React framework مع App Router
- **TypeScript** - Type safety
- **Tailwind CSS** - Utility-first CSS framework
- **Server Components** - Default rendering strategy
- **Client Components** - للمكونات التفاعلية

### Backend
- **Next.js API Routes** - للـ endpoints
- **Server Actions** - لمعالجة النماذج
- **PostgreSQL** - قاعدة بيانات علائقية
- **Drizzle ORM** - Type-safe ORM

## 📊 مخطط قاعدة البيانات

### جدول categories
```typescript
{
  id: serial (primary key)
  name: text (required)
  nameAr: text (required)
  description: text (nullable)
  descriptionAr: text (nullable)
  image: text (nullable)
  order: integer (default: 0)
  active: boolean (default: true)
  createdAt: timestamp (default: now)
}
```

### جدول products
```typescript
{
  id: serial (primary key)
  name: text (required)
  nameAr: text (required)
  description: text (nullable)
  descriptionAr: text (nullable)
  price: numeric(10,2) (required)
  image: text (nullable)
  categoryId: integer (foreign key → categories.id)
  stock: integer (default: 0)
  featured: boolean (default: false)
  active: boolean (default: true)
  createdAt: timestamp (default: now)
}
```

### جدول orders
```typescript
{
  id: serial (primary key)
  customerName: text (required)
  customerPhone: text (required)
  customerEmail: text (nullable)
  customerAddress: text (required)
  city: text (required)
  totalAmount: numeric(10,2) (required)
  status: text (default: 'pending')
  notes: text (nullable)
  createdAt: timestamp (default: now)
  updatedAt: timestamp (default: now)
}
```

### جدول orderItems
```typescript
{
  id: serial (primary key)
  orderId: integer (foreign key → orders.id)
  productId: integer (foreign key → products.id)
  productName: text (required)
  productNameAr: text (required)
  quantity: integer (required)
  price: numeric(10,2) (required)
  subtotal: numeric(10,2) (required)
}
```

### جدول settings
```typescript
{
  id: serial (primary key)
  key: text (unique, required)
  value: text (nullable)
  updatedAt: timestamp (default: now)
}
```

## 🎨 نظام التصميم

### الألوان الرئيسية
```css
/* Amber (أصفر عنبري) */
bg-amber-50 to bg-amber-900
text-amber-50 to text-amber-900

/* Orange (برتقالي) */
bg-orange-50 to bg-orange-900
text-orange-50 to text-orange-900

/* Red (أحمر) */
bg-red-50 to bg-red-900
text-red-50 to text-red-900

/* Slate (رمادي مزرق) */
bg-slate-50 to bg-slate-900
text-slate-50 to text-slate-900
```

### التدرجات اللونية
```css
/* Hero sections */
bg-gradient-to-r from-amber-600 to-orange-600

/* Backgrounds */
bg-gradient-to-br from-amber-50 via-orange-50 to-red-50

/* Admin sections */
bg-gradient-to-r from-slate-800 to-slate-900
```

## 🔄 Server Actions

### مثال: إضافة قسم
```typescript
async function createCategory(formData: FormData) {
  'use server';
  
  const name = formData.get('name') as string;
  const nameAr = formData.get('nameAr') as string;
  // ... المزيد من الحقول

  await db.insert(categories).values({
    name,
    nameAr,
    // ... البيانات
  });

  redirect('/admin/categories');
}
```

### مثال: تحديث البيانات
```typescript
async function updateCategory(id: number, formData: FormData) {
  'use server';
  
  await db.update(categories)
    .set({ /* البيانات الجديدة */ })
    .where(eq(categories.id, id));

  revalidatePath('/admin/categories');
}
```

### مثال: حذف
```typescript
async function deleteCategory(formData: FormData) {
  'use server';
  
  const id = parseInt(formData.get('id') as string);
  await db.delete(categories).where(eq(categories.id, id));
  
  revalidatePath('/admin/categories');
}
```

## 🗄️ استعلامات قاعدة البيانات

### Select
```typescript
// جلب جميع الأقسام النشطة
const activeCategories = await db
  .select()
  .from(categories)
  .where(eq(categories.active, true))
  .orderBy(categories.order);

// جلب قسم واحد
const [category] = await db
  .select()
  .from(categories)
  .where(eq(categories.id, categoryId))
  .limit(1);
```

### Insert
```typescript
const [newCategory] = await db
  .insert(categories)
  .values({
    name: 'Cookies',
    nameAr: 'الكعك',
    active: true,
  })
  .returning();
```

### Update
```typescript
await db
  .update(products)
  .set({ price: '100.00', stock: 50 })
  .where(eq(products.id, productId));
```

### Delete
```typescript
await db
  .delete(categories)
  .where(eq(categories.id, categoryId));
```

## 🎯 إضافة ميزات جديدة

### 1. إضافة جدول جديد

1. عدل `src/db/schema.ts`:
```typescript
export const newTable = pgTable('new_table', {
  id: serial('id').primaryKey(),
  name: text('name').notNull(),
  // ... المزيد من الأعمدة
});
```

2. دفع المخطط:
```bash
npx drizzle-kit push
```

### 2. إضافة صفحة جديدة

```typescript
// src/app/new-page/page.tsx
import { db } from '@/db';

export default async function NewPage() {
  const data = await db.select().from(table);
  
  return (
    <div>
      {/* المحتوى */}
    </div>
  );
}
```

### 3. إضافة API Route

```typescript
// src/app/api/new-endpoint/route.ts
import { NextResponse } from 'next/server';

export async function GET() {
  return NextResponse.json({ message: 'Hello' });
}

export async function POST(request: Request) {
  const body = await request.json();
  // معالجة البيانات
  return NextResponse.json({ success: true });
}
```

## 🔐 الأمان

### Server Actions
- جميع Server Actions يتم تنفيذها على الخادم فقط
- لا يمكن الوصول إليها من المتصفح مباشرة
- استخدم `'use server'` في أول السطر

### Prepared Statements
- Drizzle ORM يستخدم prepared statements تلقائياً
- لا حاجة للقلق من SQL injection

### Environment Variables
```typescript
// Server-side only
const dbUrl = process.env.DATABASE_URL;

// Client-side (prefix with NEXT_PUBLIC_)
const apiUrl = process.env.NEXT_PUBLIC_API_URL;
```

## 🧪 الاختبار

### اختبار Server Actions
```bash
# تشغيل TypeScript check
npm run typecheck

# بناء المشروع
npm run build

# تشغيل المشروع
npm run dev
```

### اختبار قاعدة البيانات
```bash
# الاتصال بقاعدة البيانات
psql $DATABASE_URL

# عرض الجداول
\dt

# عرض بيانات جدول
SELECT * FROM categories;
```

## 📝 Best Practices

1. **استخدم Server Components** كافتراضي
2. **استخدم Client Components** فقط عند الحاجة
3. **اكتب types واضحة** لجميع البيانات
4. **استخدم revalidatePath** بعد التعديلات
5. **تحقق من الأخطاء** في try/catch blocks
6. **استخدم semantic HTML**
7. **اجعل التصميم responsive**
8. **اختبر على متصفحات مختلفة**

## 🚀 التطوير المستقبلي

### أفكار للميزات الجديدة:

1. **نظام المصادقة**
   - إضافة NextAuth.js
   - حماية صفحات الإدارة
   - أدوار المستخدمين

2. **سلة التسوق**
   - Context API أو Zustand
   - حفظ في localStorage
   - Checkout process

3. **الدفع الإلكتروني**
   - تكامل Stripe أو PayPal
   - تأكيد الطلبات تلقائياً

4. **التقارير**
   - إحصائيات المبيعات
   - Charts مع Recharts أو Chart.js
   - تصدير Excel/PDF

5. **الإشعارات**
   - إشعارات البريد مع Resend
   - SMS مع Twilio
   - Push notifications

6. **رفع الصور**
   - تكامل مع Cloudinary أو AWS S3
   - تحسين الصور تلقائياً
   - معاينة قبل الرفع

7. **البحث والفلترة**
   - بحث في المنتجات
   - فلتر حسب السعر
   - ترتيب النتائج

8. **التقييمات والمراجعات**
   - جدول reviews
   - تقييم بالنجوم
   - تعليقات العملاء

## 🐛 استكشاف الأخطاء

### الخطأ: "relation does not exist"
- قم بتشغيل `npx drizzle-kit push`

### الخطأ: "DATABASE_URL is required"
- تأكد من وجود `.env` مع DATABASE_URL

### الخطأ: Build fails
- تحقق من `/tmp/build.log`
- تأكد من عدم وجود أخطاء TypeScript

### الصفحة لا تتحدث
- استخدم `revalidatePath()` بعد التعديلات
- أو أضف `export const dynamic = 'force-dynamic'`

## 📚 موارد إضافية

- [Next.js Documentation](https://nextjs.org/docs)
- [Drizzle ORM Documentation](https://orm.drizzle.team/)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)

---

💡 نصيحة: ابدأ بفهم الكود الموجود قبل إضافة ميزات جديدة!
