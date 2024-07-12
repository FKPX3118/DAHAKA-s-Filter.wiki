
The tiering of DAHAKA's Filter is a meticulous process designed to enhance the player's experience by ensuring that valuable items are easily identifiable and that inventory management is efficient.

&nbsp;

## The Goal of Tiering

### 1. **Spreading Item Distribution**
The primary objective is to ensure all items are distributed across a spectrum. This helps players identify the rarity and value of items more easily. By categorizing items into different tiers, players can quickly discern which items are common and which are rare, thus facilitating informed decisions about what to pick up and what to leave behind. Items should be evenly distributed across all tiers; if many items are concentrated in one tier, it indicates an imbalance that can hinder the filter's effectiveness.

### 2. **Identifying Item Value**
Another crucial goal is to make it straightforward for players to recognize the value of the items they encounter. This aids in managing inventory space more efficiently by prioritizing valuable items. Similar value items should be grouped within the same tier, and the value boundaries between tiers should be easily distinguishable by players to avoid confusion and ensure clarity.

&nbsp;

## Currency Tiering and Stacks
Currency tiering is the basis of all tiering in Path of Exile because PoE is fundamentally a trade game. The value and utility of items are often determined by their trade potential. Therefore, for currency items, tiering must account for stack sizes. Currency items often drop in stacks, and the filter must handle these appropriately. Higher-tier currency items might be highlighted even in smaller stacks, while lower-tier currency items might only be highlighted when they drop in larger stacks. This ensures that players can efficiently collect and manage their currency without unnecessary clutter.

&nbsp;

## Key Numeric Values in Tiering

### Divine/Chaos Ratio
This ratio determines the relative value of Divine Orbs to Chaos Orbs. This ratio helps in setting the value boundaries for different tiers.

### Small Stack Size
Currency exceeding the small stack size will be considered 1 tier higher.

### Large Stack Size
Currency exceeding the large stack size will be considered 2 tiers higher.

### Tier Ratio
The numeric ratio between different tier boundaries, helping to maintain a balanced and logical progression of item values.

&nbsp;

## Philosophy of Tiering

1. By setting the Chaos Orb close to the lower boundary of its tier, players can easily identify items in this tier valued at more than 1 Chaos Orb. This approach helps maintain a clear threshold for item valuation. Similarly, setting the Divine Orb the same ensures that high-value items are appropriately categorized. These two currencies are the most frequently used in trading, so making their clear delineation is crucial for effective market transactions.

2. The prices of items fluctuate throughout the different stages of a league. Consequently, it is essential to continuously update the tiering system to reflect these changes accurately. This ongoing adjustment ensures that the tiering remains relevant and useful for players, allowing them to make informed decisions based on the most current market conditions.

3. Unlike evenly distributed numerical values, item prices in the game often cluster around specific points. For instance, many items are commonly priced at 1 Chaos Orb, 1 Divine Orb, 0.5 Divine Orbs, or 0.9 Divine Orbs. Additionally, players frequently set prices at rounded values such as 5 Chaos Orbs, 10 Chaos Orbs, or multiples of 5 Chaos Orbs. It is crucial to consider these pricing patterns when establishing tiers, as they reflect common trading practices and player preferences. By accounting for these tendencies, the tiering system can more accurately represent the market and facilitate smoother transactions.

&nbsp;

## Mathmatic behind the tiering of currency
### Proof of System Consistency

Let's prove the rationality of this system

Assume we have a currency price range system, each level's price range can be represented as:

$$P_{i+1} \geq P_{i}$$

$$P_{i|\text{min}} \leq P_{i} \leq P_{i|\text{max}}$$

$$P_{i+1|\text{min}} = P_{i|\text{max}}$$

We define a constant $\text{small stack size} = k$. When an item's price is multiplied by this constant, its price range rises by one level. 

Similarly, we define a constant $\text{large stack size} = K$. When an item's price is multiplied by this constant, its price range rises by two levels.

Additionally, we define a constant $\text{tier ratio} = r$, representing the ratio of the higher level price range to the lower level price range. That is:

$$r = \frac{P_{i+1}}{P_{i}}$$

We need to prove that for each level, $r$ is a uniform value, and it must be equal to $k$; while $K$ must be the square of $k$.

### Proof Process

1. **Uniform Tier Ratio**:

	Assume $P_{i|\text{max}}$ and $P_{i+1|\text{max}}$ are adjacent level price upper bound, then:

   $$r = \frac{P_{i+1|\text{max}}}{P_{i|\text{max}}}$$

   Since $\text{small stack size} = k$, when the price is multiplied by $k$, the price range rises by one level, so:

   $$P_{i+1|\text{max}} \geq k \cdot P_{i|\text{max}}$$

   Substituting into the above equation, we get:

   $$r = \frac{P_{i+1|\text{max}}}{P_{i|\text{max}}} \geq \frac{k \cdot P_{i+1|\text{max}}}{P_{i+1|\text{max}}} = k$$

   Therefore, $$r \geq k$$

	Assume $P_{i|\text{min}}$ and $P_{i+1|\text{min}}$ are adjacent level price lower bounds, then:

	$$r = \frac{P_{i+1|\text{min}}}{P_{i|\text{min}}}$$

	Since $\text{small stack size} = k$, when the price is multiplied by $k$, the price range rises by one level, so:

	$$P_{i+1|\text{min}} \leq k \cdot P_{i|\text{min}}$$

	Substituting into the above equation, we get:

	$$r = \frac{P_{i+1|\text{min}}}{P_{i|\text{min}}} \leq \frac{k \cdot P_{i+1|\text{min}}}{P_{i+1|\text{min}}} = k$$

	Therefore, $$r \leq k$$
	
	So we can get a conclusion that $$r = k$$

2. **Large Stack Size is the Square of Small Stack Size**:

   Assume $P_{i}$ and $P_{i+2}$ are price ranges two levels apart, then:

   $$r^2 = \frac{P_{i+2}}{P_{i}}$$

   Since $\text{large stack size} = K$, when the price is multiplied by $K$, the price range rises by two levels, so:

   $$P_{i+2} = K \cdot P_{i}$$

   we already got that

   $$P_{i+1} = k \cdot P_{i}$$

   then we can get

   $$P_{i+2} = k^2 \cdot P_{i}$$

   Substituting into the above equation, we get:

   $$r^2 = \frac{P_{i+2}}{P_{i}} = \frac{k^2 \cdot P_{i}}{P_{i}} = K$$

   Therefore, $$K = r^2 = k^2$$

   meaning the large stack size is the square of the small stack size

In conclusion, we have proven that the tier ratio is a uniform value for each level, and it must be equal to the small stack size, while the large stack size must be the square of the small stack size, thus achieving the system described above.

### Determine the Tiering
