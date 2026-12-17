# Demi UGC reference library

Instagram UGC benchmarks for **Composio, Wispr Flow, Lindy and Tasklet**. The data covers Reels from creators that tag or name each brand, posted Jun 17 to Dec 17, 2026, and scraped Dec 17, 2026. Brand-owned accounts are excluded.

Use it as a quality and reference check for Demi UGC creators.

## Files
- **`Demi_UGC_Reference_Library.xlsx`**: the main workbook. Start with the *How to use* tab.
  - *Benchmarks*: last-6-month videos only (window start on Settings), excluding tool-roundup mentions. Views (median, p75, p90), engagement and paid share for each brand, split by UGC creators and influencers.
  - *Top videos*: top 10 UGC-creator videos and top 10 influencer videos per brand.
  - *Creators*: 847 creator-brand rows, with category, tier, followers, the creator's own median views, lift, latest brand video, and whether the brand ran the post as a Meta ad. Lindy includes every creator found since 2023 (108), because its creator program peaked in 2025.
  - *Videos*: all 2,586 videos, with engagement rate, lift over the creator's median, an A–D grade and a breakout flag.
  - *Settings*: the thresholds behind every category and grade. Edit the yellow cells to change them.
- **`instagram_ugc_videos.csv`**: the original raw video list (2,440 rows). It predates the Dec 18 Lindy update, which is in the workbook only.

## Categories
- **UGC creator**: under 10K followers, or under 100K followers with a median below 2K views on their own recent Reels.
- **Influencer**: everyone else, meaning they have an established audience that delivers reach.
- **Disclosure**: "Paid / partner" if the video has Instagram's paid-partnership label, #ad, or a brand partner hashtag, or if the creator's bio names the brand.

## Caveats
View counts are as of Dec 17, 2026. Only videos that tag or name the brand are included. Undisclosed paid posts show as "No disclosure". The workbook stores computed values, so any viewer shows them, and Excel or Google Sheets recalculate the formulas when Settings change.
