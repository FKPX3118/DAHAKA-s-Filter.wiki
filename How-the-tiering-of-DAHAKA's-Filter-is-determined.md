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

### 1. Divine/Chaos Ratio
This ratio determines the relative value of Divine Orbs to Chaos Orbs. This ratio helps in setting the value boundaries for different tiers.

### 2. Small Stack Size
Currency exceeding the small stack size will be considered 1 tier higher.

### 3. Large Stack Size
Currency exceeding the large stack size will be considered 2 tiers higher.

### 4. Tier Ratio
The numeric ratio between different tier boundaries, helping to maintain a balanced and logical progression of item values.

&nbsp;

## Philosophy of Tiering

1. By setting the Chaos Orb close to the lower boundary of its tier, players can easily identify items in this tier valued at more than 1 Chaos Orb. This approach helps maintain a clear threshold for item valuation. Similarly, setting the Divine Orb the same ensures that high-value items are appropriately categorized. These two currencies are the most frequently used in trading, so making their clear delineation is crucial for effective market transactions.

2. The prices of items fluctuate throughout the different stages of a league. Consequently, it is essential to continuously update the tiering system to reflect these changes accurately. This ongoing adjustment ensures that the tiering remains relevant and useful for players, allowing them to make informed decisions based on the most current market conditions.

3. Unlike evenly distributed numerical values, item prices in the game often cluster around specific points. For instance, many items are commonly priced at 1 Chaos Orb, 1 Divine Orb, 0.5 Divine Orbs, or 0.9 Divine Orbs. Additionally, players frequently set prices at rounded values such as 5 Chaos Orbs, 10 Chaos Orbs, or multiples of 5 Chaos Orbs. It is crucial to consider these pricing patterns when establishing tiers, as they reflect common trading practices and player preferences. By accounting for these tendencies, the tiering system can more accurately represent the market and facilitate smoother transactions.

&nbsp;

## Proof of rationality of this system

Assume we have a range system $P_{i}$, each level's range can be represented as:

$$
\left\{
\begin{array}{l}
P_{i+1} \geq P_{i} \\[10pt]
i \in \mathbb{N}^* \\[10pt]
P_{i} \in \left( P_{i|\text{min}} , P_{i|\text{max}} \right] \\[10pt]
P_{i+1|\text{min}} = P_{i|\text{max}} \\[10pt]
P_{1|\text{min}} = 0
\end{array}
\right.
$$

 we define valuable $\text{tier ratio} = r$, representing the ratio of the higher level price range to the lower level price range. That is:

$$r(x)= \frac{P_{i+1}}{P_{i}}$$

### 1. Proof of Uniform Tier Ratio
To prove that every point in the interval $P_{i+1}$ can be obtained using a constant $r \cdot P_i$, we can follow these steps:

**Define the intervals**:
	$$
	\left\{
	\begin{array}{l}
    P_i \in (P_{i|\text{min}}, P_{i|\text{max}}]\\[10pt]
    P_{i+1} \in (P_{i+1|\text{min}}, P_{i+1|\text{max}}]\\
	\end{array}
	\right.
	$$
	**Given conditions**:
   	$$
	\left\{
	\begin{array}{l}
   P_{i+1|\text{min}} = P_{i|\text{max}}\\[10pt]
   P_{1|\text{min}} = 0\\[10pt]
   P_{i|i = \infty} \in (P_{i|\text{min}}, \infty)\\
	\end{array}
	\right.
	$$
	The mathematical theory that can explain the uniformity of $\text{tier ratio r}$  is **Interval Arithmetic** and **Geometric Progressions**.

**Interval Arithmetic**
Interval arithmetic deals with intervals rather than precise values. In your case, each level's price range is represented as an interval. The condition $P_{i+1|\text{min}} = P_{i|\text{max}}$ ensures that the intervals are connected, meaning the maximum value of one interval is the minimum value of the next. This connection allows us to use a constant ratio $r$ to move from one interval to the next.

**Geometric Progressions**
A geometric progression (or geometric sequence) is a sequence of numbers where each term after the first is found by multiplying the previous term by a fixed, non-zero number called the common ratio. In your system, the price ranges can be seen as forming a geometric progression where:

$$
P_{i+1} = r \cdot P_i
$$

This relationship holds for all points within the intervals, not just the boundary points. The condition $P_{i+1|\text{min}} = P_{i|\text{max}}$ ensures that the intervals are connected in such a way that the ratio $r$ can be consistently applied across the entire range.

**Detailed Explanation**
Given the condition
$$
P_{i+1|\text{min}} = P_{i|\text{max}}
$$
This means that the minimum value of the interval $P_{i+1}$ is equal to the maximum value of the interval $P_i$. Now, assume there exists a constant $r$ such that:

$$
P_{i+1} = r \cdot P_i
$$

where $$P_i \in (P_{i|\text{min}}, P_{i|\text{max}}]$$

Since $P_{i+1|\text{min}} = P_{i|\text{max}}$, we can substitute $P_{i|\text{max}}$ into the equation:

$$
P_{i+1|\text{min}} = r \cdot P_{i|\text{min}}
$$

This implies that:

$$
P_{i|\text{max}} = r \cdot P_{i|\text{min}}
$$

For any point $P_{i+1}$ within the interval $(P_{i+1|\text{min}}, P_{i+1|\text{max}}]$, there exists a corresponding point $P_i$ within the interval $(P_{i|\text{min}}, P_{i|\text{max}}]$ such that:

$$
P_{i+1} = r \cdot P_i
$$

This is because the relationship $P_{i+1} = r \cdot P_i$ holds for all points in the interval, not just the boundary points. Therefore, every point in the interval $P_{i+1}$ can be expressed as a multiple of a point in the interval $P_i$ by the constant $r$.

In summary, the condition $P_{i+1|\text{min}} = P_{i|\text{max}}$ ensures that the intervals are connected in such a way that the ratio $r$ can be consistently applied across the entire range, allowing us to express any point in $P_{i+1}$ as $r \cdot P_i$.

&nbsp;

### 2. Proof of Relationship between Stack Size and Tier Ratio

We define a constant $\text{small stack size}=k$. When an item's price is multiplied by this constant, its price range rises by one level. 

$$k \cdot P_{i} \in (P_{i+1|\text{min}} , P_{i+1|\text{max}}]$$

Similarly, we define a constant $\text{large stack size} = K$. When an item's price is multiplied by this constant, its price range rises by two levels.

$$K \cdot P_{i} \in (P_{i+2|\text{min}} , P_{i+2|\text{max}}]$$

We need to prove that in order to satisfy this system perfectly, for each level, $r$ should be equal to $k$; while $K$ must be the square of $k$.

Assume $P_{i|\text{max}}$ and $P_{i+1|\text{max}}$ are adjacent level price upper bound, then:

   $$r = \frac{P_{i+1|\text{max}}}{P_{i|\text{max}}}$$

   Since $\text{small stack size} = k$, when the price is multiplied by $k$, the price range rises by one level, so:

   $$P_{i+1|\text{max}} \geq k \cdot P_{i|\text{max}}$$

   Substituting into the above equation, we get:

   $$r = \frac{P_{i+1|\text{max}}}{P_{i|\text{max}}} \geq \frac{k \cdot P_{i+1|\text{max}}}{P_{i+1|\text{max}}} = k$$

   Therefore, $$r \geq k$$

Assume $P_{i|\text{min}}$ and $P_{i+1|\text{min}}$ are adjacent level price lower bounds, then:

$$r = \frac{P_{i+1|\text{min}}}{P_{i|\text{min}}}$$

Since $\text{small stack size}=k$, when the price is multiplied by $k$, the price range rises by one level, so:

$$P_{i+1|\text{min}} \leq k \cdot P_{i|\text{min}}$$

Substituting into the above equation, we get:

$$r = \frac{P_{i+1|\text{min}}}{P_{i|\text{min}}} \leq \frac{k \cdot P_{i+1|\text{min}}}{P_{i+1|\text{min}}} = k$$

Therefore, $$r \leq k$$

Combining these results, we have:
   $$ r \geq k \quad \text{and} \quad r \leq k $$

Thus, it follows that:
   $$ r = k $$

Therefore, we have rigorously proved that the tier ratio $r$ is indeed equal to the constant $k$.

&nbsp;

Assume $P_{i}$ and $P_{i+2}$ are price ranges two levels apart, then:

$$r^2 = \frac{P_{i+2}}{P_{i}}$$

Since $\text{large stack size} = K$, when the price is multiplied by $K$, the price range rises by two levels, so:

$$P_{i+2} = K \cdot P_{i}$$

we already got that

$$P_{i+1} = k \cdot P_{i}$$

Then we can get

$$P_{i+2} = k^2 \cdot P_{i}$$

Substituting into the above equation, we get:

$$r^2 = \frac{P_{i+2}}{P_{i}} = \frac{k^2 \cdot P_{i}}{P_{i}} = K$$

Therefore, $$K = r^2 = k^2$$

meaning the large stack size is the square of the small stack size

&nbsp;

In conclusion, we have proven that the tier ratio must be equal to the small stack size, while the large stack size must be the square of the small stack size, thus achieving the system described above.

&nbsp;

## Determine the Tiering

### 1. Practical Tiering Implementation

In practice, tiering is typically divided into the following categories:

-   **S Tier**: This is the highest tier, usually containing the most valuable and rare items. For example, Divine Orbs are typically classified in the S Tier and are marked with a distinct “ting” sound to ensure players can immediately recognize their importance.
    
-   **A Tier**: This tier includes items of high value, though not as rare as those in the S Tier. Players often prioritize picking up these items when they encounter them.
    
-   **B Tier**: Items in this tier have moderate value and are commonly encountered during gameplay. While not as valuable as A or S Tier items, they are still worth picking up.
    
-   **C Tier**: Items in this tier have lower value and are frequently found in the game. Players may choose to pick these items up depending on their specific needs.
    
-   **D Tier**: This tier contains the least valuable items, which players often ignore unless they have a specific use for them.
    
-   **E+ Tier**: This tier includes items with special uses that, while not highly valuable, can be useful in certain situations.
    
-   **E- Tier**: Items in this tier have extremely low value and are generally not worth the player’s attention.
    
-   **Supplies 1**: This tier includes basic supplies such as potions and common materials that are essential during gameplay.
    
-   **Supplies 2**: This tier includes advanced supplies such as high-level potions and rare materials that are particularly useful in specific scenarios.
    

Assume Divine Orbs are S tier, once the tier for Chaos Orbs is determined, the tier ratio $r$ is quickly established, which in turn helps determine the stack size $k$ and $K$. However, since the tier ratio $r$ is not necessarily an integer, the small stack size $k$ cannot be exactly equal to $r$. This is a common situation in practical applications, so we need to set an appropriate stack size and minimize any resulting side effects.

Because item prices are discrete, even if the system cannot be perfectly implemented as previously defined, the prices of items may still fall within the correct range. This means that through reasonable adjustments and optimizations, the tiering system can closely approximate the ideal theoretical state in practice.
