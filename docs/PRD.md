## 1. What this is
Crypto Fantasy League is a platform where users create fantasy portfolios of cryptocurrencies, earning points based on crypto performance during defined time periods. It targets crypto enthusiasts and fantasy sports fans, offering a gamified way to engage with digital assets.

## 2. Target users
- **Alex**: Tech-savvy software engineer, actively trades crypto, seeks new engagement with the market. Would switch for gamification and competition.
- **Jamie**: Marketing professional, new to crypto, experienced in fantasy sports. Would switch for a fun, educational entry into crypto.

## 3. Core features (MVP)
1. **Portfolio Creation (P0)**
   - Allows users to create/manage crypto portfolios.
   - Solves engagement through gamification.
   - Acceptance: Given a user, when selecting cryptos, then they can save/view their portfolio.

2. **Scoring System (P0)**
   - Calculates points from crypto performance.
   - Adds competition and strategy.
   - Acceptance: Given a portfolio, when market data updates, then the score recalculates accurately.

3. **Leaderboard (P0)**
   - Displays user rankings by scores.
   - Encourages competition and engagement.
   - Acceptance: Given updated scores, when viewing leaderboard, then correct rankings display.

4. **Community Features (P1)**
   - Forums and chat for strategy and trends.
   - Builds community, enhances retention.
   - Acceptance: Given a user, when accessing community, then they can post/interact.

5. **Real-time Market Data Integration (P0)**
   - Provides real-time crypto prices/trends.
   - Ensures informed user decisions.
   - Acceptance: Given market changes, when viewing data, then latest prices/trends display.

6. **Educational Content (P2)**
   - Offers crypto/market strategy tutorials.
   - Educates users, especially newcomers.
   - Acceptance: Given a user, when accessing content, then relevant materials are available.

## 4. What we are NOT building in v1
- Advanced trading features (e.g., stop-loss, margin trading).
- Integration with real exchanges for trading.
- Mobile app (initially web-based).
- Support for NFTs or non-crypto assets.

## 5. Business model & monetization
- **Revenue model**: Freemium with premium subscriptions.
- **Pricing**: Free tier; Premium at $9.99/month for advanced features.
- **Unit economics**: Cost per user $2/month; revenue per premium $9.99/month. 20% premium conversion for profitability.
- **Monetization timeline**: Free at launch; charge after 3 months with premium features.

## 6. Competitive landscape
- **CoinFantasy**: Good game experience, lacks community features.
- **FantasyCrypto**: Limited crypto options, outdated UI/UX.
- **Differentiation**: Unique scoring with real-time data, strong community focus.

## 7. Success metrics
- **Day 1**: 100 users sign up and create portfolios.
- **Month 1**: 1,000 active users, 20% using community features.
- **Month 6**: 10,000 active users, 2,000 premium subscriptions.

## 8. Technical constraints
- Must handle real-time market data updates with latency under 2 seconds.
- Secure user authentication to protect data and portfolios.