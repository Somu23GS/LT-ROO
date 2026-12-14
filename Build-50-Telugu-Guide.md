# Build 50 — Photo Fix, Coin Reset, Animated Rankings

## 1. Abnormal Photos Fix
- Before/After photos ఇప్పుడు Configలో కూడా భద్రపరచబడతాయి.
- Reload చేసిన తర్వాత ఫోటో కనిపించకపోవడం నివారించబడింది.
- Google photo నెమ్మదిగా load అయినా alternate thumbnail try చేయబడుతుంది.
- ఫోటో ఖచ్చితంగా తెరవకపోతే **Photo unavailable · Tap to open original** వస్తుంది.

## 2. Coin Reset — లైవ్‌లో పూర్తయింది
- గత spent coins: **2,050**
- ఇప్పుడు spent coins: **0**
- అందరి scratch redemptions మరియు పాత Premium activations clear చేయబడ్డాయి.
- అందరి earned coins తిరిగి calculate అయ్యాయి.
- Manohar balance: **2,050 coins**
- Scratch cards మళ్లీ వాడవచ్చు.
- Reward app names, links, costs మారవు.
- Recovery backup: `coin_reward_reset_backup_v1` Configలో మరియు `coin-reward-reset-backup-2026-12-05.json` ఫైల్‌లో ఉంది.

## 3. తదుపరి Reset ఎలా చేయాలి?
**Admin Panel → YouTube Premium Concept Reward → Reset All Coin Usage & Scratch Locks → Yes, Reset All**

Reset చేయబడటానికి ముందు backup తప్పనిసరిగా save అవుతుంది. ఇది అందరి employeesకి వర్తిస్తుంది.

## 4. Rankings Animation
- **Dashboard → Top 5 Employee Coins Ranking → View All Ranks**
- ప్రతి employeeకి profile photo (ఉన్నచోలే) కనిపిస్తుంది.
- Available, Earned, Spent coins వేర్వేరుగా కనిపిస్తాయి.
- Balance numbers 0 నుండి actual balance వరకు animationతో పెరుగుతాయి.
- Photo లేనప్పుడు employee initials కనిపిస్తాయి.
- Found/closed/suggestions మరియు level కూడా కనిపిస్తాయి.

## 5. Update
Build 50 ZIPలోని అన్ని files ఒకే folderలో upload చేయండి. Backup fileను app packageలో విడగొట్టాల్సిన అవసరం లేదు.
