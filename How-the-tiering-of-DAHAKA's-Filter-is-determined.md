
The tiering of DAHAKA's Filter is a meticulous process designed to enhance the player's experience by ensuring that valuable items are easily identifiable and that inventory management is efficient.

&nbsp;

## The Goal of Tiering

### 1. **Spreading Item Distribution**
The primary objective is to ensure all items are distributed across a spectrum. This helps players identify the rarity and value of items more easily. By categorizing items into different tiers, players can quickly discern which items are common and which are rare, thus facilitating informed decisions about what to pick up and what to leave behind. Items should be evenly distributed across all tiers; if items cluster heavily within a single tier, this creates imbalance and reduces the filter’s effectiveness.

### 2. **Identifying Item Value**
Another crucial goal is to make it straightforward for players to recognize the value of the items they encounter. This aids in managing inventory space more efficiently by prioritizing valuable items. Items of similar value should be grouped within the same tier, and the value boundaries between tiers should be easily distinguishable by players to avoid confusion and ensure clarity.

&nbsp;

## Currency Tiering and Stacks
Currency tiering is the basis of all tiering in Path of Exile because PoE is fundamentally a trade game. The value and utility of items are often determined by their trade potential. Therefore, for currency items, tiering must account for stack sizes. Currency items often drop in stacks, and the filter requires dedicated rules to handle stack sizing. Higher-tier currency items might be highlighted even in smaller stacks, while lower-tier currency items might only be highlighted when they drop in larger stacks. This ensures that players can efficiently collect and manage their currency without unnecessary clutter.

&nbsp;

## Core Numeric Parameters of Tiering

### 1. Divine/Chaos Ratio
This ratio determines the relative value of Divine Orbs to Chaos Orbs. This ratio helps in setting the value boundaries for different tiers.

### 2. Small Stack Size
Currency exceeding the small stack size will be considered 1 tier higher.

### 3. Large Stack Size
Currency exceeding the large stack size will be considered 2 tiers higher.

### 4. Tier Ratio
The fixed numerical ratio between adjacent tier value boundaries, helping to maintain a balanced and logical progression of item values.

&nbsp;

## Philosophy of Tiering

1. By setting the Chaos Orb close to the lower boundary of its tier, players can easily identify items in this tier valued at more than 1 Chaos Orb. This approach helps maintain a clear threshold for item valuation. Similarly, setting the Divine Orb the same ensures that high-value items are appropriately categorized. These two currencies are the most frequently used in trading, so clear delineation of these two currencies is critical for effective market transactions.

2. The item prices fluctuate across league stages. Consequently, it is essential to continuously update the tiering system to reflect these changes accurately. This ongoing adjustment ensures that the tiering remains relevant and useful for players, allowing them to make informed decisions based on the most current market conditions.

3. Unlike evenly distributed numerical values, item prices in the game often cluster around specific points. For instance, many items are commonly priced at 1 Chaos Orb, 1 Divine Orb, 0.5 Divine Orbs, or 0.9 Divine Orbs. Additionally, players frequently set prices at rounded values such as 5 Chaos Orbs, 10 Chaos Orbs, or multiples of 5 Chaos Orbs. It is crucial to consider these pricing patterns when establishing tiers, as they reflect common trading practices and player preferences. By accounting for these tendencies, the tiering system can more accurately represent the market and facilitate smoother transactions.

&nbsp;

## Rationality Verification of the Tiering System

Based on the above philosophy, a mathematical model can be built to verify the internal consistency of this tiering system. Assume we have a range system $P_{i}$, each level's range can be represented as:

$$
\begin{cases}
P_{i+1} \geq P_{i} \\
i \in \mathbb{N}^* \\
P_{i} \in \left( P_{i|\text{min}} , P_{i|\text{max}} \right] \\
P_{i+1|\text{min}} = P_{i|\text{max}} \\
P_{1|\text{min}} = 0
\end{cases}
$$

we define $\text{tier ratio} = r$, representing the ratio of the higher level price range to the lower level price range. That is:

$$r= \frac{P_{i+1}}{P_{i}}$$

### 1. Proof of Uniform Tier Ratio
To prove that every point in the interval $P_{i+1}$ can be obtained using a constant $r \cdot P_i$, we can follow these steps:

**Define the intervals**:

$$
\begin{cases}
P_i \in (P_{i|\text{min}}, P_{i|\text{max}}]\\
P_{i+1} \in (P_{i+1|\text{min}}, P_{i+1|\text{max}}]\\
\end{cases}
$$

**Given conditions**:

$$
\begin{cases}
P_{i+1|\text{min}} = P_{i|\text{max}}\\
P_{1|\text{min}} = 0\\
P_{i|i = \infty} \in (P_{i|\text{min}}, \infty)\\
\end{cases}
$$

The mathematical theory that can explain the uniformity of $\text{tier ratio r}$  is **Interval Arithmetic** and **Geometric Progressions**.

**Interval Arithmetic**

Interval arithmetic deals with intervals rather than precise values. In this case, each level's price range is represented as an interval. The condition $P_{i+1|\text{min}} = P_{i|\text{max}}$ ensures that the intervals are connected, meaning the maximum value of one interval is the minimum value of the next. This connection allows us to use a constant ratio $r$ to move from one interval to the next.

**Geometric Progressions**

A geometric progression (or geometric sequence) is a sequence of numbers where each term after the first is found by multiplying the previous term by a fixed, non-zero number called the common ratio. In this system, the price ranges can be seen as forming a geometric progression where:

$$
P_{i+1} = r \cdot P_i
$$

This relationship holds for all points within the intervals, not just the boundary points. The condition $P_{i+1|\text{min}} = P_{i|\text{max}}$ ensures that the intervals are connected in such a way that the ratio $r$ can be consistently applied across the entire range.

**Detailed Explanation**

Given the condition $P_{i+1|\text{min}} = P_{i|\text{max}}$, This means that the minimum value of the interval $P_{i+1}$ is equal to the maximum value of the interval $P_i$. Now, assume there exists a constant $r$ such that:

$$
P_{i+1} = r \cdot P_i
$$

where 

$$P_i \in (P_{i|\text{min}}, P_{i|\text{max}}]$$

Since $P_{i+1|\text{min}} = P_{i|\text{max}}$, we can substitute $P_{i|\text{max}}$ into the equation:

$$
P_{i+1|\text{min}} = r \cdot P_{i|\text{min}}
$$

This implies that:

$$
P_{i|\text{max}} = r \cdot P_{i|\text{min}}
$$

For any point $P_{i+1} \in (P_{i+1|\text{min}}, P_{i+1|\text{max}}]$, there exists a corresponding point $P_i \in (P_{i|\text{min}}, P_{i|\text{max}}]$ such that:

$$
P_{i+1} = r \cdot P_i
$$

This is because the relationship $P_{i+1} = r \cdot P_i$ holds for all points in the interval, not just the boundary points. Therefore, every point in the interval $P_{i+1}$ can be expressed as a multiple of a point in the interval $P_i$ by the constant $r$.

In summary, the condition $P_{i+1|\text{min}} = P_{i|\text{max}}$ ensures that the intervals are connected in such a way that the ratio $r$ can be consistently applied across the entire range, allowing us to express any point in $P_{i+1}$ as $r \cdot P_i$.

&nbsp;

### 2. Proof of Relationship between Stack Size and Tier Ratio

We define a constant $\text{small stack size}=k$. When the total value of a currency stack is multiplied by this constant, the stacked tier is elevated by one level. 

$$k \cdot P_{i} \in (P_{i+1|\text{min}} , P_{i+1|\text{max}}]$$

Similarly, we define a constant $\text{large stack size} = K$. When an item's price is multiplied by this constant, its price range rises by two levels.

$$K \cdot P_{i} \in (P_{i+2|\text{min}} , P_{i+2|\text{max}}]$$

We need to prove that in order to satisfy this system perfectly, for each level, $r$ should be equal to $k$; while $K$ must be the square of $k$.

Assume $P_{i|\text{max}}$ and $P_{i+1|\text{max}}$ are adjacent level price upper bound, then:

$$r = \frac{P_{i+1|\text{max}}}{P_{i|\text{max}}}$$

Since $\text{small stack size} = k$, when the price is multiplied by $k$, the price range rises by one level, so:

$$P_{i+1|\text{max}} \geq k \cdot P_{i|\text{max}}$$

Substituting into the above equation, we get:

$$r = \frac{P_{i+1|\text{max}}}{P_{i|\text{max}}} \geq \frac{k \cdot P_{i|\text{max}}}{P_{i|\text{max}}} = k$$

Therefore, 

$$r \geq k$$

Assume $P_{i|\text{min}}$ and $P_{i+1|\text{min}}$ are adjacent level price lower bounds, then:

$$r = \frac{P_{i+1|\text{min}}}{P_{i|\text{min}}}$$

Since $\text{small stack size}=k$, when the price is multiplied by $k$, the price range rises by one level, so:

$$P_{i+1|\text{min}} \leq k \cdot P_{i|\text{min}}$$

Substituting into the above equation, we get:

$$r = \frac{P_{i+1|\text{min}}}{P_{i|\text{min}}} \leq \frac{k \cdot P_{i|\text{min}}}{P_{i|\text{min}}} = k$$

Therefore, 

$$r \leq k$$

Combining these results, we have:

$$r \geq k \quad \text{and} \quad r \leq k$$

Thus, it follows that:

$$r = k$$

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

Therefore, 

$$K = r^2 = k^2$$

meaning the large stack size is the square of the small stack size

&nbsp;

In conclusion, we have proven that the tier ratio must be equal to the small stack size, while the large stack size must be the square of the small stack size, thus achieving the system described above.

&nbsp;

## Determine the Tiering

### 1. Tiering Category

In practice, tiering is typically divided into the following categories:

-   **S Tier**: This is the highest tier, usually containing the most valuable and rare items. For example, Divine Orbs are typically classified in the S Tier and are marked with a distinct “ting” sound to ensure players can immediately recognize their importance.
    
-   **A Tier**: This tier includes currencies of high value, though not as rare as those in the S Tier. But it still stays pretty rare to encounter.
    
-   **B Tier**: Currencies in this tier have moderate value and are more commonly encountered during gameplay. While not as valuable as A or S Tier items, they are very much worth picking up.
    
-   **C Tier**: Items in this tier have lower value and are frequently found in the game.
    
-   **D Tier**: This tier contains even lower valuable currency, which players pick often.
    
-   **E+ Tier**: This tier includes currencies or shards with low value, while not highly valuable, normal player still need picking them up.
    
-   **E- Tier**: This tier includes currencies or shards of very low value, might still worth picking at league start or in certain situations.
    
-   **F Tier (Supplies 1)**: This tier includes extremely low value shards and materials, not worth picking up after league start.
    
-   **G Tier (Supplies 2)**: This tier includes shitty materials and shards, better never check them at all.

### 2. Practical Case Adjustments

Assume Divine Orbs are the S tier baseline for easier explanation. According to the previously described system, once the tier of Chaos Orbs is determined, the tier ratio $r$ is quickly established. This ratio helps determine the stack sizes $k$ and $K$. However, since the tier ratio $r$ is not necessarily an integer, the small stack size $k$ cannot be exactly equal to $r$. This is a common situation in practical applications, so we need to set an appropriate stack size and minimize any resulting side effects.

Because item prices are discrete, even if the system cannot be perfectly implemented as previously defined, the prices of items may still fall within the correct range. This means that through reasonable adjustments and optimizations, the tiering system can closely approximate the ideal theoretical state in practice.

&nbsp;

**2.1 Let's check a perfect example**

<img src="https://github.com/user-attachments/assets/a2c93afb-a742-45cb-afa2-cba0d4adf8e9" alt="Image" width="800">

In this scenario, Chaos Orbs are placed in the D tier. The tier ratio $r$ is set to 3.01 to ensure the equivalent stack value remains just around the amplified window. The small stack size is 3, and the large stack size is 9, which works really well and psychologically satisfying. However, the Divine/Chaos ratio must be slightly higher than 81.26, which won't be the case commonly and constantly.

&nbsp;

**2.2 Let’s check another example**

On day 3 of the Necropolis league, the Divine/Chaos ratio is around 107. Assuming Chaos Orbs are still in the D tier, the tier ratio $r$ is calculated as $107^{0.25} = 3.22$.

<img src="https://github.com/user-attachments/assets/9b50afd6-6434-4093-8537-918f73150ee1" alt="Image" width="800">


The deviation $\delta$ has risen to 20.03%. To reduce this, we can adjust the stack size values.

<img src="https://github.com/user-attachments/assets/d220746a-e6d7-4b68-aa62-00fb59eefd71" alt="Image" width="800">


By setting the small stack size to 3 and the large stack size to 10, we successfully lower $\delta$ to 10.39%. While this is not perfect, in certain situations, the equivalent stack value may not jump to the correct tier. Considering the small stack size percentage is 93.17%, there is a chance that a 3-stack currency’s equivalent value remains at its original tier. Mathematically, this chance is only 6.83%, but in practice, the case is more complex. Currency values are not evenly distributed, and many currencies share common trading values, such as 1 Chaos Orb.

We need to adjust the base 1 Chaos tier value from 0.99 to slightly lower than the small stack size percentage 93.17%. This ensures that 1-c currencies function correctly.

<img src="https://github.com/user-attachments/assets/3d67d921-64b0-47a3-a6d5-22d722e6dd32" alt="Image" width="800">

Divine/Chaos ratio decreased to 99.98，we have to decide new $r$ but we can see that all data will change according to it, but in practice the convergence is rapid, so finally we can decide the value

<img src="https://github.com/user-attachments/assets/a5b8e382-87f3-4210-b195-347ee591058d" alt="Image" width="800">

&nbsp;

**2.3 Let's check an extreme example**

Let's assume Divine/Chaos ratio has reaching its peak which is 300, let's see what happens

<img src="https://github.com/user-attachments/assets/650cb2ac-c03d-4003-b6e5-e8f7b943c84e" alt="Image" width="800">

The high tier ratio $r$ of 4.23 has compressed the distribution of low-tier currencies. However, in a magic-find league with such a high Divine/Chaos ratio, low-tier currencies are typically not displayed. Additionally, a high tier ratio $r$ results in a very steep distribution for high-tier currencies. To address this, we can attempt to lower the base tier for Chaos Orbs to E+ tier.

<img src="https://github.com/user-attachments/assets/717a5911-b2e8-4058-ad5a-b17ad7dc170b" alt="Image" width="800">

Conversely, if the Divine/Chaos ratio becomes very low one day, we can also raise the base tier for Chaos Orbs to achieve a better tier ratio.

&nbsp;

**2.4 Lock the Variable as Needed**

We can choose to lock the variable at the desired value. For example, we can set the perfect ratio $r$ to around 3, with a small stack size of 3 and a large stack size of 9. This approach leads us to a certain chaos base tier. In this scenario, we typically won’t achieve a sharp chaos tier; instead, the chaos value remains in the middle of the tier.

<img src="https://github.com/user-attachments/assets/81fb7bf7-5632-40da-9351-98dc6197d359" alt="Image" width="800">

&nbsp;

## Conclusion

The tiering system in DAHAKA's Filter is designed to optimize the player's experience by making valuable items easily identifiable and ensuring efficient inventory management. By categorizing items into different tiers and adjusting the tier ratio and stack sizes, we can create a balanced and logical progression of item values. This system not only helps players make informed decisions about what to pick up but also adapts to the fluctuating market conditions throughout a league.

Through mathematical proofs and practical adjustments, we have demonstrated the rationality and effectiveness of this tiering system. While the ideal theoretical state may not always be perfectly achievable due to the discrete nature of item prices, reasonable adjustments and optimizations allow us to closely approximate it in practice. This ensures that players can enjoy a streamlined and efficient gameplay experience, focusing on the most valuable and relevant items.

By continuously updating and refining the tiering system, we can maintain its relevance and usefulness, helping players navigate the complex economy of Path of Exile with confidence and ease.

