# 🎮 The Golden Age of Video Games

![Video Game Image](video_game.jpg)

Video games are big business: the global gaming market is projected to be worth more than $300 billion by 2027. With so much money at stake, major publishers are incentivized to create the next big hit. But are games getting better, or has the golden age of video games already passed?

In this project, I analyzed critic and user scores alongside sales data for the top 400 video games released since 1977 to identify the release years that were most highly regarded and explore the business side of the industry.

---

## 📌 Guiding Questions
- What are the top ten best-selling video games of all time?
- Which years received the highest average ratings from critics?
- When were the "Golden Years" of gaming where both users and critics broadly agreed on high ratings?

---

## 📂 The Data

The database contains several tables with information on sales and reviews:

### `game_sales`
| Field Name   | Description                                      |
| ------------ | ------------------------------------------------ |
| `name`       | Name of the video game                           |
| `platform`   | Gaming platform                                  |
| `publisher`  | Game publisher                                   |
| `developer`  | Game developer                                   |
| `games_sold` | Number of copies sold (millions)                 |
| `year`       | Release year                                     |

### `reviews`
| Field Name     | Description                                      |
| -------------- | ------------------------------------------------ |
| `name`         | Name of the video game                           |
| `critic_score` | Critic score according to Metacritic             |
| `user_score`   | User score according to Metacritic               |

*Note: The database also includes pre-computed tables `users_avg_year_rating` and `critics_avg_year_rating` for advanced year-over-year analysis.*

---

## 🛠️ Project Steps

### 1. Top Ten Best Sellers
- Built a query to identify the top ten best-selling games based on `games_sold`.
- Sorted results in descending order to highlight the most successful titles.

### 2. Top Rated Years (Critics)
- Joined `game_sales` and `reviews` to find the average critic score per year.
- Filtered for years with at least four games released to ensure a representative sample size.
- Rounded average scores to two decimal places and identified the top ten highest-rated years.

### 3. Identifying Golden Years
- Combined `critics_avg_year_rating` and `users_avg_year_rating` to compare perspectives.
- Filtered for years where either the average critic score OR user score was over 9.
- Calculated the difference (`diff`) between critic and user scores to find points of agreement or divergence.

---

## ✅ Key Deliverables
- **`best_selling_games`**: A list of the top 10 games by sales.
- **`critics_top_ten_years`**: The 10 years with the highest average critic ratings.
- **`golden_years`**: A DataFrame identifying years where both critics and users were exceptionally satisfied.

---

## 🧰 Skills Used
- SQL (PostgreSQL)
- Data Aggregation (`AVG`, `COUNT`)
- Table Joins (`INNER JOIN`)
- Data Filtering (`WHERE`, `HAVING`, `OR`)
- Mathematical Operations (Calculating differences between scores)
- Data Sorting (`ORDER BY`)
