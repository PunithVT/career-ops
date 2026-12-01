# EP 43 · CDN Explained: Why the Same Image Loads Fast in Mumbai but Slow in Chennai (Cache Leaks, Stale Images, System Design Interview)

| | |
|---|---|
| Category | System Design & Scaling |
| Duration | 78.8 s |
| Video | [images-load-fast-in-mumbai-slow-in-chennai-cdns-001.mp4](https://raw.githubusercontent.com/PunithVT/career-ops/main/interview-prep-videos/videos/images-load-fast-in-mumbai-slow-in-chennai-cdns-001.mp4) |
| Cover / thumbnail | [images-load-fast-in-mumbai-slow-in-chennai-cdns-001.jpg](https://raw.githubusercontent.com/PunithVT/career-ops/main/interview-prep-videos/covers/images-load-fast-in-mumbai-slow-in-chennai-cdns-001.jpg) |
| Subtitles | [images-load-fast-in-mumbai-slow-in-chennai-cdns-001.srt](https://raw.githubusercontent.com/PunithVT/career-ops/main/interview-prep-videos/subtitles/images-load-fast-in-mumbai-slow-in-chennai-cdns-001.srt) |

![cover](https://raw.githubusercontent.com/PunithVT/career-ops/main/interview-prep-videos/covers/images-load-fast-in-mumbai-slow-in-chennai-cdns-001.jpg)

## Instagram caption
```
EP 43 · Same product photo: 80 ms in Mumbai, 900 ms in Chennai. 'Just compress it' doesn't explain that gap.

Picture an online store whose only warehouse (the origin) is in the US. Mumbai already has a local warehouse with a copy, so Mumbai is fast. Chennai has none yet, so every Chennai order makes the long trip. Compression shrinks the parcel, but the trip stays just as long.

A CDN (Content Delivery Network) puts local warehouses near big cities and fills them on demand. The first order is a cache miss, so the warehouse fetches the item once and keeps a copy. Every order after that is a cache hit, served locally.

The trap: a CDN is a SHARED cache. Cache the /cart page by URL and Priya gets Rahul's cart. Mark personal pages private or no-store.

(80 ms vs 900 ms are example numbers.)

After your upload, Chennai shows the old photo... is that edge broken, or working? 👇

Send this to a friend who has an interview coming up.
Follow @interviewtrap.ai for daily interview traps.

Animated emoji: Noto Emoji Animation by Google, CC BY 4.0 (creativecommons.org/licenses/by/4.0). Modified (resized/re-timed).

#SystemDesign #CDN #Caching #TechInterview #WebPerformance #SoftwareEngineer #InterviewTrapAI
```

## YouTube Shorts
**Title:** EP 43 · CDN Explained: Why the Same Image Loads Fast in Mumbai but Slow in Chennai #Shorts

**Description:**
```
EP 43 · Same product photo: 80 ms in Mumbai, 900 ms in Chennai. 'Just compress it' doesn't explain that gap.

Picture an online store whose only warehouse (the origin) is in the US. Mumbai already has a local warehouse with a copy, so Mumbai is fast. Chennai has none yet, so every Chennai order makes the long trip. Compression shrinks the parcel, but the trip stays just as long.

A CDN (Content Delivery Network) puts local warehouses near big cities and fills them on demand. The first order is a cache miss, so the warehouse fetches the item once and keeps a copy. Every order after that is a cache hit, served locally.

The trap: a CDN is a SHARED cache. Cache the /cart page by URL and Priya gets Rahul's cart. Mark personal pages private or no-store.

(80 ms vs 900 ms are example numbers.)

After your upload, Chennai shows the old photo... is that edge broken, or working? 👇

Send this to a friend who has an interview coming up.
Follow @interviewtrap.ai for daily interview traps.

Animated emoji: Noto Emoji Animation by Google, CC BY 4.0 (creativecommons.org/licenses/by/4.0). Modified (resized/re-timed).

#SystemDesign #CDN #Caching #TechInterview #WebPerformance #SoftwareEngineer #InterviewTrapAI #Shorts
```
**Tags:** SystemDesign, CDN, Caching, TechInterview, WebPerformance, SoftwareEngineer, InterviewTrapAI, interview preparation, tech interview, Shorts
**Category:** Education · **AI voice disclosed:** yes · **Made for kids:** no

## Cover text
SLOW ONLY IN CHENNAI?
