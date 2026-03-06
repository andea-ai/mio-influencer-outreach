# Campaign Tracking & KPIs

## Key Performance Indicators

### Primary KPIs

| Metric | Description | Target | Measurement |
|--------|-------------|--------|-------------|
| Invite Requests | Users requesting early access from influencer content | [Set based on campaign] | UTM tracking, unique codes |
| Cost Per Invite Request | Total spend / invite requests | < $10 | Calculate monthly |
| Conversion Rate | Invite requests / total reach | > 0.1% | Platform analytics + internal |

### Secondary KPIs

| Metric | Description | Target | Measurement |
|--------|-------------|--------|-------------|
| Total Reach | Impressions across all influencer content | [Set per campaign] | Platform analytics |
| Engagement Rate | (Likes + comments + saves + shares) / reach | > 3% | Platform analytics |
| Brand Mentions | Organic mentions of Mio | Upward trend | Social listening tools |
| Sentiment Score | Positive vs negative mentions | > 80% positive | Manual review / AI tools |
| Follower Growth | New followers on Mio channels | [Set per campaign] | Platform analytics |

## Tracking Infrastructure

### UTM Parameters

Use consistent UTM parameters for all influencer links:

```
https://mio.fyi?utm_source=[platform]&utm_medium=influencer&utm_campaign=[campaign_name]&utm_content=[influencer_name]
```

**Example:**
```
https://mio.fyi?utm_source=instagram&utm_medium=influencer&utm_campaign=oneweek_challenge&utm_content=jane_doe
```

### Unique Invite Codes

Assign unique codes to each influencer:
- Format: `MIO-[INITIALS]-[RANDOM]`
- Example: `MIO-JD-7X2K`
- Track redemptions in your invite system

### Link Shorteners

Use trackable short links:
- Bitly for general use
- Platform-specific (Instagram link in bio tools)
- Include influencer identifier in short URL

## Campaign Tracking Sheet

Track each campaign using this format:

| Field | Description |
|-------|-------------|
| Campaign Name | Unique identifier |
| Influencer | Name and handle |
| Platform | Instagram, TikTok, YouTube, etc. |
| Tier | Nano, Micro, Mid, Macro |
| Start Date | Campaign start |
| End Date | Campaign end |
| Content Type | Reel, Story, Video, Post, etc. |
| Deliverables | Specific content agreed upon |
| Cost | Total payment/value |
| Unique Code | Assigned invite code |
| UTM Link | Tracking link provided |
| Reach | Total impressions |
| Engagement | Likes, comments, saves, shares |
| Invite Requests | Tracked conversions |
| CPR | Cost per invite request |
| Notes | Performance notes, learnings |

## Reporting Cadence

### Weekly
- Check influencer content went live
- Note immediate engagement metrics
- Follow up on pending deliverables
- Log invite requests from past week

### Monthly
- Calculate total reach and engagement
- Sum invite requests and calculate CPR
- Identify top-performing influencers
- Analyze content type performance
- Budget reconciliation

### Quarterly
- Review overall ROI
- Assess influencer tier performance
- Update strategy based on learnings
- Plan next quarter campaigns
- Refresh influencer roster

## Performance Benchmarks

### Engagement Rate by Platform

| Platform | Poor | Average | Good | Excellent |
|----------|------|---------|------|-----------|
| Instagram | < 1% | 1-3% | 3-6% | > 6% |
| TikTok | < 3% | 3-6% | 6-10% | > 10% |
| YouTube | < 2% | 2-4% | 4-6% | > 6% |
| Twitter | < 0.5% | 0.5-1% | 1-2% | > 2% |

### Cost Per Invite Request by Tier

| Tier | Expected CPR Range |
|------|-------------------|
| Nano | $2 - $8 |
| Micro | $5 - $15 |
| Mid-tier | $8 - $25 |
| Macro | $15 - $40 |

## Tools Recommended

### Analytics & Tracking
- **Google Analytics** - Website traffic and conversions
- **Bitly** - Link tracking
- **UTM.io** - UTM parameter management

### Social Listening
- **Brand24** - Mention monitoring
- **Sprout Social** - Social analytics
- **Mention** - Real-time alerts

### Influencer Management
- **Notion** - Database and tracking
- **Airtable** - Campaign management
- **Grin** or **Aspire** - Full influencer platforms

### Communication
- **Gmail + Templates** - Outreach
- **Streak** - CRM in Gmail
- **Mixmax** - Email tracking

## Attribution Model

Since influencer marketing often has delayed or indirect attribution:

1. **First-touch attribution** - Credit to first influencer touchpoint
2. **Unique codes** - Direct attribution via codes
3. **Post-campaign surveys** - "How did you hear about us?"
4. **Time-decay** - Weight recent touchpoints higher

## Sample Dashboard Metrics

```
┌─────────────────────────────────────────────────────────┐
│                  MONTHLY DASHBOARD                       │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  INVITE REQUESTS          TOTAL REACH                   │
│  ████████████  847       ████████████  2.4M             │
│  ↑ 23% vs last month     ↑ 15% vs last month            │
│                                                          │
│  ENGAGEMENT RATE          COST PER REQUEST              │
│  ████████████  4.2%      ████████████  $7.82            │
│  ↑ 0.5% vs last month    ↓ $1.20 vs last month          │
│                                                          │
│  TOP PERFORMERS                                         │
│  1. @jane_productivity - 142 requests, $4.23 CPR        │
│  2. @wellness_mike - 98 requests, $5.10 CPR             │
│  3. @mom_of_three - 87 requests, $6.44 CPR              │
│                                                          │
│  CONTENT PERFORMANCE                                    │
│  Reels: 52% of requests                                 │
│  YouTube: 28% of requests                               │
│  Stories: 12% of requests                               │
│  Posts: 8% of requests                                  │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

## Learnings Log

Document key learnings after each campaign:

| Date | Learning | Action Taken |
|------|----------|--------------|
| [Date] | Reels outperform static posts 3:1 | Prioritize Reel deliverables |
| [Date] | Morning posts get more engagement | Recommend 8-10am posting |
| [Date] | Parenting niche has highest conversion | Increase parenting influencer budget |
