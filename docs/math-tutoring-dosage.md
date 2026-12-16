# Mathematics tutoring dosage table

Lemma Akademi (Turkish-language online LGS maths tutoring) coded the weekly dose of four tutoring studies (six arms) on 4 December 2026: only one of the six rows states minutes per session.

```csv
study,grades,sessions_per_week,minutes_per_session,weeks,total_minutes,outcome
Gortazar_2023_ES,7-8,3,50,8,1200,"test +0.262 SD (p=0.066); grade +0.48 SD (p=0.0248)"
Carlana_2024_IT_2020,6-8,,,~6,"~1080 (3 h/week)","test +0.157 SD (5% level)"
Carlana_2024_IT_2022,6-8,,,~6,"~1080 (3 h/week)","test +0.207 SD (5% level)"
Kraft_2022_US,6-8,,,12,,"iReady +0.068, IAR +0.077 SD (n.s.); up to 18 sessions"
Shah_2026_US_pairs,6-8,2,,Jan-May 2024,,"MAP +0.23 SD (p=0.004)"
Shah_2026_US_trios,6-8,3,,Jan-May 2024,,"MAP +0.421 RIT points (p=0.696)"
```

## Fields

- `total_minutes` is derived and left empty where a field is missing: sessions × minutes × weeks (Gortazar: 3 × 50 × 8 = 1,200); for the Italian arms, 3 hours a week × about 6 weeks × 60 = about 1,080.
- Empty cells mean the value is not recorded in our table, not zero.
- `outcome` copies the study's own measure; SD and RIT points are not comparable.

## Limits

Six rows from four studies, different outcomes and settings; none is an LGS study. The table does not rank doses.
