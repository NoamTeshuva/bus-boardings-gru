# באילו שעות עולים נוסעים לקו אוטובוס?

פרויקט מסכם בקורס למידה עמוקה. לכל קו, כיוון ויום בשבוע חוזים איזה חלק מהעולים עולה בכל אחת מ-24 השעות, עם רשת GRU דו-כיוונית ב-Keras.

## קבצים
- `bus_boardings_gru.ipynb`: הקוד המלא, כולל התוצאות
- `data/processed/hourly_profiles_all.csv`: עליות ונסיעות לפי שעה, לכל קו, כיוון ויום
- `data/processed/line_info_all_parsed.csv`: מאפייני הקווים

## הרצה
[פתיחה ב-Google Colab](https://colab.research.google.com/github/NoamTeshuva/bus-boardings-gru/blob/main/bus_boardings_gru.ipynb), ואז Run all. הנתונים נטענים לבד. זמן ריצה: כ-10 עד 15 דקות.

## מקור הנתונים
אתר מר קו (markav.net), הורד ב-18 וב-19 בדצמבר 2026. הערכים הם ממוצעים של יום טיפוסי בתקופת שגרה.
