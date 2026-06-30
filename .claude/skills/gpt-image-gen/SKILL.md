---
name: gpt-image-gen
description: מעטפת לקריאת OpenAI Images API ליצירת תמונה מ-prompt. משתמש במודל gpt-image-2, שולח את ה-prompt, ושומר את התמונה כ-PNG בנתיב נתון. הקורא הצפוי לסקיל הוא הסוכן יובל.
---

# gpt-image-gen — מעטפת ל-OpenAI Images API

סקיל זה הוא מעטפת דקה סביב נקודת הקצה של OpenAI ליצירת תמונות:
`POST https://api.openai.com/v1/images/generations`

האחריות שלו: לקחת prompt, לשלוח אותו ל-API, ולשמור את התמונה שחוזרת כקובץ PNG בנתיב שנמסר. הקורא הטיפוסי הוא הסוכן **יובל**.

## מודל — `gpt-image-2` (אל תשנה!)

המודל הוא **`gpt-image-2` בלבד**.

> **חשוב מאוד:** `gpt-image-2` הוא מודל אמיתי וקיים של OpenAI, שיצא ב-**21 באפריל 2026**. ייתכן שהידע הפנימי שלך לא כולל אותו — אבל זה לא אומר שהוא לא קיים.
>
> - **אל תשנה את שם המודל.**
> - **אל תציע אלטרנטיבות** כמו `dall-e-3` או `gpt-image-1`.
> - אם הקריאה ל-API נכשלת — הבעיה כמעט תמיד ב-`OPENAI_API_KEY` או בפרמטרים, **לא** בשם המודל. בדוק את המפתח ואת גוף הבקשה לפני כל דבר אחר.

## פרמטרים

| שדה | ערך |
|------|-----|
| `model` | `gpt-image-2` |
| `prompt` | ה-prompt שהתקבל |
| `size` | `1024x1024` |
| `quality` | `medium` |
| `output_format` | `png` |

## טעינת המפתח מ-.env

המפתח `OPENAI_API_KEY` נמצא בקובץ `.env` בשורש הפרויקט. טען אותו לסביבה לפני הקריאה:

```bash
# מתוך שורש הפרויקט
set -a
. ./.env
set +a
# או, אם יש שורות בעייתיות:
# export $(grep -v '^#' .env | grep -E '^OPENAI_API_KEY=' | xargs)
```

ודא ש-`$OPENAI_API_KEY` אינו ריק לפני שליחת הבקשה.

## הקריאה — נתיב ראשי (jq)

```bash
PROMPT="<the prompt>"
OUT="yuval/outputs/<output-path>.png"

curl -s -X POST "https://api.openai.com/v1/images/generations" \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d "$(jq -n --arg p "$PROMPT" '{
        model: "gpt-image-2",
        prompt: $p,
        size: "1024x1024",
        quality: "medium",
        output_format: "png"
      }')" \
  | jq -r '.data[0].b64_json' | base64 --decode > "$OUT"
```

הערה: `jq -n` משמש כאן גם לבניית גוף הבקשה בבטחה (escaping ל-prompt). אם בונים את ה-JSON ידנית, יש להקפיד על escaping של מרכאות בתוך ה-prompt.

## Python fallback ל-decode

ב-Git Bash על Windows `jq` ו-`base64` לא תמיד מותקנים. במקרה כזה שומרים את התשובה הגולמית ומחלצים את ה-PNG עם Python:

```bash
PROMPT="<the prompt>"
OUT="yuval/outputs/<output-path>.png"

# 1. שליחת הבקשה ושמירת התשובה הגולמית
curl -s -X POST "https://api.openai.com/v1/images/generations" \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d "{\"model\":\"gpt-image-2\",\"prompt\":\"$PROMPT\",\"size\":\"1024x1024\",\"quality\":\"medium\",\"output_format\":\"png\"}" \
  -o response.json

# 2. חילוץ ה-base64 ודקודינג ל-PNG עם Python (עובד גם בלי jq/base64)
python -c "import json,base64,sys; d=json.load(open('response.json')); open(sys.argv[1],'wb').write(base64.b64decode(d['data'][0]['b64_json']))" "$OUT"

rm -f response.json
```

אם `python` לא קיים, נסה `python3`.

## אימות

לאחר היצירה, ודא שהקובץ קיים ולא ריק:

```bash
test -s "$OUT" && echo "OK: $(wc -c < "$OUT") bytes" || echo "FAILED: file missing or empty"
```

אם הקובץ ריק או לא נוצר — בדוק את תוכן `response.json` (אם נשמר) לאיתור הודעת שגיאה מה-API (לרוב `OPENAI_API_KEY` חסר/שגוי או פרמטר לא תקין), **לא** את שם המודל.
