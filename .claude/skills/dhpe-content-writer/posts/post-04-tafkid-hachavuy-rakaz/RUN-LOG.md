# RUN-LOG — Post 04: התפקיד החבוי של הרכז החברתי

**Run date:** 2026-12-30 05:05 UTC
**Trigger:** routine `dhpe-write-wed` (trigger_id: trig_012q3aNbsTmeDz8oKt5FnK3m)
**Mode:** write-and-publish (יום רביעי, חודש 1 / שבוע 2, נישה 3 — רכז חברתי)

## בחירת פוסט

לפי content-plan/24-posts-plan.md, הפוסט הבא בתור ליום רביעי הוא:
- חודש 1 / שבוע 2 / רביעי / נישה 3 → "התפקיד החבוי של הרכז החברתי"
- Focus keyword: תפקיד הרכז החברתי
- post-02 (רביעי שבוע 1) כבר בסטטוס draft-ready מקומי (חסום בפרוקסי).
- post-04 היה היחיד ב-folder posts/ ללא post-content.html (רק feeding-email-DRAFT.md).

## אימות ב-WordPress

```
curl -u '<redacted>' 'https://www.dhpe.co.il/wp-json/wp/v2/posts?search=...&status=any'
→ HTTP 000 (connect_rejected, agent-proxy 403; host not allowed for this session)
```

לא ניתן לאמת דרך API האם הפוסט כבר פורסם. מתוך הפלן ומבנה folder posts/, הפוסט עדיין לא נכתב.

## בדיקת סיפור אישי מדניאל

```
Gmail search: from:dh052597@gmail.com (רכז חברתי OR תפקיד) newer_than:3d
→ 1 thread (1a2c2297052ad72d, 2026-12-29 14:17:05 UTC)
→ זה המייל feeding שנשלח ע"י המערכת לדניאל (self-send), לא תשובה של דניאל.
→ אין תשובה מדניאל בשרשור.
```

**החלטה:** הפוסט נכתב ללא סיפור אישי. תואם את ההנחיה בתבנית feeding-email:
"אם לא תגיב עד 07:30 ביום רביעי, הפוסט ייכתב עם האיכות הרגילה — פשוט בלי הסיפור האישי שלך."

## מחקר רשת

חיפוש: "תפקיד הרכז החברתי בבית ספר אחריות משימות"

**תוצאות (משרד החינוך / פורטל פדגוגי):**
- meyda.education.gov.il/files/Mazkirut_Pedagogit/MikzootAzmaeem/social/who.pdf
- meyda.education.gov.il/files/Mazkirut_Pedagogit/MikzootAzmaeem/social/coordinator-role.pdf
- meyda.education.gov.il/files/Mazkirut_Pedagogit/MikzootAzmaeem/social/tafkid.pdf
- pop.education.gov.il/flexible-matriculation-program/skills-coordinator/

**ניתוח פערים:** כל התוצאות ברשת הן מסמכי תפקיד רשמיים — מתמקדות בהגדרה הפורמלית
(לוח שנה חברתי, הטמעת תוכנית ליבה, ריכוז פעילויות, קשר עם הנהלה). אף תוצאה לא
מדברת על **העבודה החבויה** — תיווך, זיהוי מוקדם, תחזוקת קשר. זה בדיוק הזווית של
DHPE: לא לחזור על ההגדרה הרשמית, אלא להאיר את החלק שאף אחד לא מדבר עליו.

## כתיבה

- **אורך:** 2,133 מילים בעברית (חריגה קלה מעל 2,000; תואם צפיפות post-03 של 1,945).
- **מבנה:** AEO opening + 6 H2 + 4 H3 (ארבעת החלקים החבויים) + FAQ.
- **CTA:** כפול — בסעיף מחיר ובסיכום, שניהם לעמוד contact של DHPE.
- **הבהרת 15 תלמידים לפעילות:** כלולה ב-H2 של מחירון.
- **Schema FAQ:** מובנה ב-script type="application/ld+json" בסוף ה-HTML (5 שאלות).
- **קישורים פנימיים:** 3 (blog, contact x2).

## העלאה ל-WordPress

```
curl -u '<redacted>' -X POST 'https://www.dhpe.co.il/wp-json/wp/v2/posts' \
  -H 'Content-Type: application/json; charset=utf-8' --data-binary @wp-payload.json
→ HTTP 000 (connect_rejected, agent-proxy 403 — host not in session network policy)
```

**סטטוס:** ❌ חסום. Payload שמור מקומית ב-`wp-payload.json` (26,267 bytes), מוכן
להעלאה ידנית ע"י דניאל מהמחשב שלו (ה-env vars עם ה-credentials שם; אין צורך
להעתיק אותם לכאן ולא לשום commit).

## שליחת מייל הודעה

```
smtplib.SMTP_SSL('smtp.gmail.com', 465) → gaierror: Name or service not known
smtplib.SMTP('smtp.gmail.com', 587)      → gaierror: Name or service not known
```

**סטטוס:** ❌ חסום (אותו issue מתועד ב-RUN-LOGs של post-01, post-02, post-03
ובכל ה-DRAFTs בחודשים האחרונים).

**Fallback:** שימוש ב-Gmail MCP send_message. תקדים — ה-feeding email מ-29.12
נשלח כך (לפי labelIds SENT בתיבה).

## עדכונים לתכנון

- 24-posts-plan.md: סטטוס post-04 מועבר מ-`pending` ל-`draft-ready (local, not
  uploaded — WP blocked by proxy)` — אותו פורמט כמו post-02.

## פתרון חוזר (חודשים)

להוסיף ל-egress allowlist של ה-environment ב-Settings → Network policy:
- `www.dhpe.co.il:443`
- `smtp.gmail.com:465`
- `smtp.gmail.com:587`

עד שזה ייפתר, כל ריצת write-and-publish תסתיים עם טיוטה מקומית בלבד שדורשת
העלאה ידנית.
