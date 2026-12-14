# Reward Scratch Cards — Build 49

## 1. Admin — apps add చేయడం
1. **Admin Panel** తెరవండి.
2. **Reward Scratch Cards** విభాగం కనిపిస్తుంది.
3. App/Reward name, Coin cost, Open/Download link నమోదు చేయండి.
4. **Add Reward** పట్టుడతండి.
5. ఉన్న appని మార్చాలంటే **Edit**, తీసేయాలంటే **Delete** వాడండి.
6. YouTube Premium మరియు Disney+ Hotstar defaultుగా ఉంటాయి; వాటిని కూడా edit/delete చేయవచ్చు.

## 2. Employee — scratch చేయడం
1. Employee **Dashboard** లేదా **My Profile** తెరవండి.
2. తగినన్ని coins ఉన్న app కి scratch card కనిపిస్తుంది.
3. వేళ్లతో లేదా mouseతో coatingని scratch చేయండి.
4. Scratch పూర్తయిన వెంటనే:
   - ఆ app కి సిద్ధం చేసిన fixed coins తగ్గుతాయి.
   - **Open / Download** link కనిపిస్తుంది.
5. Links browserలో app/site తెరవగలదు లేదా download చేయగలదు.

## 3. ముఖ్యమైన rules
- ఒక employee ఒక appని **ఒకసారి మాత్రమే** redeem చేయగలరు.
- Redeem చేసిన link Dashboard మరియు My Profileలో reload తర్వాత కూడా ఉంటుంది.
- Coins తగ్గిన తర్వాత balance, level మరియు rankingలో deduction కనిపిస్తుంది.
- Breakdowns/downtime కోసం coins తగ్గవు.
- Admin మాత్రమే apps, links, costs ని మార్చగలరు.
- Reward appని delete చేసినా అయినే past redemption history మరియు ఖర్చు చేసిన coins record ఉంటాయి.
- ఇది link reveal మాత్రమే; actual subscription purchase లేదా account grant ఈ app చేయదు.

## 4. Backend
అన్ని settings existing Google **Config** collectionలో save అవుతాయి:
- `reward_apps_v1` — apps, links, costs
- `reward_redemptions_v1` — employee redemption history

కొత్త Sheet, columns లేదా Apps Script upgrade అవసరం లేదు.

## 5. Update
Build 49 ZIPలోని అన్ని files ఒకే folderలో upload చేయండి. ఒక్క index.html మాత్రమే upload చేయవద్దు.
