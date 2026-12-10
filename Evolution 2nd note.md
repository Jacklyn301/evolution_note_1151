---
title: Evolution 2nd note

---

# Evolution 2nd note
## chapter 9
### 生物種
- 概念由Ernst Mayr 提出
- 到底是 "能相互交配，並可以產生可孕下一代的個體"，還是 "自然狀況下可以自由繁殖下一代的個體"
- 也就是說，如果非自然狀況下可以產生可孕下一代，那麼他還是生物種嗎? 🤔

#### 通常可以分成...
- **morphological**: 只要長的像的，就可以分為同一個物種
- **ecological**: 佔有同樣生態位的群體，就是同一物種
- **phylogenetic**: 在演化樹上為一個clade的，就是一個物種

#### 定義生物種的問題
- 要是兩個類群 (可以交配產生下一代的動物) 的群體，住很遠，這樣他們平常根本不會交配，他們還算是同種嗎?
- 植物的雜交種可能也能活很好啊，甚至可以為偶數套數，因此產生下一代的配子，那植物會不會全部都是一個物種?
- 只用無性生殖的生物怎麼辦?
- 滅絕的生物怎麼辦??

#### 型態上面區分的爭議
- 要是發現趨同演化，怎麼辦? 例如... 大薊跟仙人掌? 💀

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/convergent_evolution_in_a_cactus_and_a_euphorb_1118.png)

#### 目前最常用的: phylogenetic
- 他的唯一問題，就是分起來很麻煩啦 🙂

#### introgression
- 兩個不同物種雜交後，雜交後代再與其中一個親本物種反覆回交，最後讓另一物種的部分基因進入這個物種的 gene pool
- 假設有兩個物種：
  - Species A：AA
  - Species B：BB
    

兩者發生 hybridization，產生子代

$$AA \times BB \rightarrow AB$$ 

- 如果這個 hybrid 具有 fertility，就可能再與 Species A 交配 (也就是所謂的 "回交")
- 那第一代 backcross offspring 平均會有: 

$$\frac{3}{4}A+\frac{1}{4}B$$

- 接著繼續與 Species A 回交...

$$\text{Backcross} \times A$$

- 經過多代後，後代的 genome 大部分來自 Species A，但可能仍保留來自 Species B 的部分 DNA。**這就是 introgression**

##### 例子在這裡~

- 人類跟尼安德塔人
- 現代人類的祖先曾與 Neanderthals 發生 hybridization
- 部分現代非洲以外族群的基因組中，保留了來自 Neanderthals 的 DNA
- 這些遺傳片段透過世代間的繁殖與 recombination，進入現代人類族群的 gene pool

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/Human-ancestors-with-marked-projections-of-facial-and-dentognathic-appearances-compared.webp)

### 生殖隔離
- 分成兩種: 合子前跟合子後

#### 合子前
- 生態上的隔離，例如: 
  - 空間或是生活區域不一
  - 棲息偏好不一
  - 習慣出現的時間不一
  - 遷出的成本過高

> [!Tip]
> - Me: 你一直秀自己的腳是有什麼毛病? :3

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/prezygotic_barrier_introduction_1204.png)

- 交配的障礙
  - 授粉者根本不一樣
  - 求偶行為不一
  - 機械上生殖器官無法相容 (例如果蠅的生殖結構可能有所不同)

 ![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/different_genital_structure_between_different_Drosophila_1204.png)
 
#### 合子後
- 子代偏好的生態系不符合母系生態系
- 行為上面出現不一樣
- 子代本身不孕
- hybrid好幾代之後，fitness會越來越低

#### 到底他所謂的生物種是甚麼?
> - *Species are groups of actually or potentially interbreeding natural populations, which are reproductively isolated from other such groups...*
> - 生物種是在自然的狀況下包含一群可以自由繁殖下一代的個體或族群們。不同物種之間因為生殖隔離，在自然的情況下不會相互繁殖
> -- Ernst Mayr

- 這一段才是Ernst Mayr想要表達的概念
- 如果合子本身會因為各種原因無法形成，即使子代可孕或是健康，他們依然不是同一物種 🐱

#### 袖蝶
- 兩個袖蝶可以產生F1，不是因為他沒辦法產生合子，而是因為F1太容易被吃掉了o_o
- 因此兩種袖蝶就是不同物種

### DMI
- Dobzhansky-Muller 不相容性
- 兩個族群各自演化出來的基因變異，在自己的族群裡都沒問題，但當它們重新組合在同一個基因組中時，卻可能互相衝突。

> [!Tip]
> - 也就是：單獨看都正常，放在一起就出事 💀

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/Dobzhansky-Muller_incompatibilities_(DMIs)_1204.png)

#### 互換導致的 DMIs
- 此圖說明的是是小型橈足類 (copepod)，圖中比較兩個不同族群的個體及其雜交後代。
  - Red：Population A，母方族群。
  - Blue：Population B，父方族群。
- 紅色、藍色的長條：代表核染色體（nuclear chromosomes）。
- 圓形：代表 mitochondrion，也就是粒線體

#### 到多少代後出問題
- $F_1$ hybrid：第一代雜交後代，存活率反而上升到約 0.60
- 這很有趣，第一代並沒有立即出現 fitness decline
- 可能的原因包括 **heterosis (雜種優勢)**，以及某些有害隱性變異被另一方的 allele 遮蔽。
- $F_3$ hybrid：第三代雜交後代，存活率下降到約 0.44。

> [!Tip]
> - 為什麼 $F_1$ 活得好好的，到了 $F_3$ 卻開始出問題？

- 隨著世代繁殖，recombination 會重新排列來自兩個族群的 alleles
- 原本在各自族群中共同演化、彼此相容的基因組合，可能被拆散，形成新的 allele combinations
- 其中某些組合可能產生 DMI，你可以看到 $F_3$ 底下呈現的染色體亂七八糟的嵌合在一起
- 提升survival的方法，就是透過backcross (回交)，讓整體的嵌合體更偏向父系或是母系一點

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/chromosomal_recombination_cause_DMIs_in_copepod_1204.png)

#### 染色體重排導致的DMIs
- 它展示的是西伯利亞的 common shrew (普通鼩鼱，Sorex araneus) 不同 chromosomal races 之間的 hybrid zone
- 可以發現，圖中有兩個族群：
  - Novosibirsk
  - Tomsk
- 左側與右側分別代表兩個族群的染色體排列。
- 灰色圓點是 centromere，旁邊的字母代表不同染色體臂
- 你會發現兩個族群的染色體組合不一樣。
- 這類差異與 **Robertsonian translocation (羅伯遜易位)** 有關 (**兩個小的變成一個大的**)

#### 配對悲劇
- 正常情況下，兩條同源染色體配對形成 bivalent
- 但當染色體發生融合或重排時，可能需要多條染色體一起配對，形成 **chain multivalent (鏈狀多價體)**
- 這可能導致分離發生問題，配子不育

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/Robertsonian_translocation_cause_chromosomal_chain_multivalent_in_Sorex_araneus_1204.png)

#### 授粉者的影響
- Pollinator preference (授粉者偏好) 會影響植物的 reproductive isolation
- 蜜蜂和蜂鳥不會以完全相同的方式尋找花朵。
  - 蜜蜂通常會被花朵的顏色、形狀、氣味以及可供降落的結構吸引
  - 蜂鳥則能利用長喙與懸停飛行，從管狀花朵吸取花蜜
- 所以兩種植物逐漸演化出不同的 floral traits，也就逐漸形成不同的授粉者偏好

#### 所以如果hybrid
- Hybrid 的花朵可能不再符合任何一種授粉者的最佳偏好，例如...
   - 花朵不夠開放，蜜蜂不容易有效授粉。
   - 花朵又不夠細長，蜂鳥也不一定偏好。
- 這就可能降低 hybrid 的 pollination success

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/two_types_of_monkeyflower_and_their_hybrid_1204.png)

#### 數據說話
- 五個選項代表不同 reproductive barriers 對兩個物種之間生殖隔離的貢獻程度
- 數值越大，代表該 barrier 越重要
- 可以發現，Elevation 和 Pollinator 兩項就占了絕大部分的隔離貢獻
- 也就是說，這兩種植物主要不是因為 hybrid 生下來就死掉或不育才維持物種界線
- 相反地，它們在受精之前就已經有很強的 reproductive barriers

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/elevation_and_pollynator_is_the_main_reason_in_monkeyflower_for_reproductive_barrier_1204.png)

### speciation 的產生原因
#### 生態種化
- Ecological speciation
- Reproductive isolation 不一定是演化的直接目標
- 它可以是族群適應不同環境時，意外產生的副作用

#### sexual selection
- 性擇不只可以造成物種形成，還可能在沒有明顯地理隔離的情況下，促進族群分化
- 而且這屬於前合子隔離

> [!Tip]
> - 媽的就因為叫聲不一樣你們就要自己分自己是不是啦 😾

- 非洲維多利亞湖（Lake Victoria）的慈鯛魚（cichlid fishes）是非常有名的研究案例
- 某些物種的雄魚具有不同體色，而雌魚會依照體色選擇配偶
- 研究發現，水下光環境會影響不同顏色的可見度...
  - 某些環境下，紅色雄魚比較容易被辨識
  - 另一些環境下，藍色雄魚比較容易被辨識
- 當光環境改變，雌魚辨認與偏好雄魚的能力也可能改變。

> [!Important]
> - Sensory environment → Mate preference → Sexual selection → Reproductive isolation

- 這種情況常與 Sensory drive (感官驅動) 的概念連結
- 當環境影響動物如何接收訊號、辨識配偶時，擇偶偏好就可能隨環境分化

#### 多倍體
##### autopolyploidy
- 意思是染色體組全部來自同一個物種
- 假設某植物原本是 diploid...

$$2n=2x$$

- 它有兩套染色體...

$$AA$$

- 如果發生 chromosome nondisjunction（染色體不分離），產生未減數配子 (unreduced gamete)，原本應該是 $n=x$ ，卻變成 $2x$ 
- 當兩個  $2x$ 配子結合，或者未減數配子與正常配子結合，就可能形成 polyploid offspring (4n)

例如：

$$AA \longrightarrow AAAA$$

##### allopolyploidy
- 這次不是同一個物種自己加倍，而是兩個不同物種先 hybridize，再發生 chromosome doubling
- 假設...
  - Species 1 = AA
  - Species 2 = BB
- 兩個物種交配後

$$AA \times BB$$

- 各自產生正常配子...

$$A + B \rightarrow AB$$

- 形成 hybrid：

$$AB$$

- 但是 A 和 B 是來自不同物種的染色體組，可能無法正常進行 homologous pairing
- 因此 hybrid 可能具有很低的 fertility，但如果接著發生...

$$AB \rightarrow AABB$$

- 就有機會恢復正常的 meiosis

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/polyploidy_in_Tragopogon_1204.png)

#### peripatric speciation
- 周邊物種形成，也就是一小群個體離開原本的大族群，在地理分布的邊緣建立新族群，最後逐漸形成新物種
- 其中的機制包含創始者效應跟遺傳漂變等等

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/kingfisher_land_to_New_Guinea_that_result_in_peripatric_speciation_1204.png)

#### allopatric speciation
- 一個族群被一分為二，因為 "地理隔離" 的關係
- 地理隔離後，雙方的基因或是性狀差異開始變多 (divergence)
- 一直到雙方出現生殖隔離後，種化完成

#### sympatric speciation
- 沒有地理隔離，在同一地理區域內形成 reproductive isolation
- 至於是怎麼做到的，額，可能是多倍體，可能是性擇啥的

#### parapatric speciation
- 相鄰族群處於不同環境導致的種化
- 但不像是allopatric一樣隔離地理，這可能是 "同一個地區的環境不一" 導致
- 也就是說，理論上gene flow還是有可能發生，只是他就沒發生，反而divergence

|類型|地理隔離|主要特色|
|---|---|---|
|Allopatric|有|Geographic barrier|
|Peripatric|有|Small peripheral population|
|Parapatric|沒有完全隔離|Adjacent populations, limited gene flow|
|Sympatric|沒有|Reproductive isolation within same area|

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/allopatric_parapatric_and_sympatric_speciation_1204.png)

---

## chapter 10
### 前情提要
- hermaphrodite: 雌雄同體，這包含動物 (例如渦蟲)、兩性花 (例如朱槿)
- genochorism (雌雄異體)，主要描述動物，例如猿類
- dioecious (雌雄異株)，例如蘇鐵

> [!Tip]
> - 雌雄同體至少可以確定子代的出現 (自花授粉、孤雌生殖)
> - 雌雄異體雖然無法保證子代一定會有，但是你可以增加多形性 (polymorphism)

- 對於長尾巧織雀，或是孔雀，他們的尾巴很長，這對雄性來說不利於個體生存，但是可以增加雌性對自己的興趣 (額，好像沒有道理?? 🙂)

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/selection_caused_by_tail_length_competition_for_mates_1204.png)

- 雄性尾羽變長，並沒有提高 survival，但可以提高 mating success
- 一隻雄鳥可能不會因為尾巴比較長而活得更久，卻可能因為尾巴比較長而獲得更多交配機會

> [!Note]
> - 當然，提高mating不只是更吸引雌性，也可以是 "讓其他雄性難以接近雌性" (??)

![image](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/refs/heads/main/tail_length_increase_fitness_due_to_sexual_selection.jfif)

#### sperm competition
- 豆娘在交配過程中，雄性不只是把自己的 sperm 傳給雌性，還可能在交配過程中，先把雌性體內其他雄性的 sperm 移除
- 豆娘有一種特殊的交配方式，稱為 tandem formation
- 雄性會用腹部末端的附肢夾住雌性的頭部或前胸，形成圖上方的姿勢
- 交配時，雌性會將腹部彎曲，接觸雄性第二性生殖器的位置
- 某些物種的雄性會利用 penis 上的特殊結構: 
    - 進入雌性的生殖道
    - 移除或重新排列先前雄性留下的 sperm
    - 再將自己的 sperm 傳入雌性體內。
- 這種現象稱為 Sperm displacement

![image](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/damselfly_copulation_in_anatomy_1118.png)

#### 殺嬰行為
- Infanticid，在動物行為學中指的是個體殺死同種的幼年個體 (通常是尚未獨立的 offspring)
- 以獅子為例，想像一個情境...
   - 一群雌獅已經有了幼崽
   - 一群新的雄獅擊敗原本的雄獅，取得 pride 的控制權
   - 新雄獅殺死原本雄獅的幼崽
   - 雌獅失去幼崽後，較早恢復繁殖能力
   - 新雄獅因此有機會與雌獅交配，繁殖自己的後代

#### Lactational amenorrhea
- 在某些哺乳動物中，哺乳會抑制雌性的排卵或延遲恢復繁殖
- 當幼崽死亡、哺乳停止後，雌性可能較早恢復繁殖能力
- 因此，新進入族群的雄性可能透過殺死前任雄性的幼崽，增加自己繁殖後代的機會

### 性擇的影響
- 最直接的幫助，就是提高自己配子未來形成子代的機率

#### 知覺偏見
- perceptual biases
- 一個基因影響多種不同性狀，假設 Gene X 同時影響...
  - 動物辨認食物顏色的能力
  - 動物對特定顏色的視覺偏好
  - 雌性對雄性體色的偏好
- 這時候就可能發生一件有趣的事情...
- 假設某種魚生活在有橘色食物的環境，並且某些遺傳變異讓魚類**更容易辨認橘色食物**
- 這些魚比較容易找到食物，因此自然選擇於是增加了相關遺傳變異的頻率
- 但問題來了 ! 如果這些遺傳變異也會影響雌性的視覺偏好，那麼**雌性可能同時開始偏好具有橘色特徵的雄性**

> [!Tip]
> - 自然選擇原本是在改善 food detection
> - 相關基因同時影響 mating preference
> - 擇偶偏好因此隨著其他性狀的選擇而改變

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/perceptual_biases--take_orange_color_in_male_guppy_for_example.png)

#### 優良基因假說
- 也被稱為 Good genes hypothesis
- 途中兩個軸分別代表...
   - X-axis: Redness of father，父親體色的紅色程度
   - Y-axis: Offspring infected by tapeworm (%)，後代受到絛蟲感染的比例
- 圖中有來自不同 pond 的觀察資料，黑色曲線表示整體趨勢

> [!Note]
> - 整體的傾向為 negative correlation
> - 父親越紅，後代被 tapeworm 感染的比例越低

- 雄性鮮豔的體色可能是一種 condition-dependent trait (依賴個體生理狀態的性狀)
- 也就是說，表現出鮮豔體色可能需要一定的生理條件。例如可能是...
  - 足夠的營養資源
  - 正常的生理功能
  - 良好的健康狀態
  - 有能力維持色素相關的生理機制
- 如果體色表現與健康狀態相關，雌性就可能利用這個外觀訊號選擇配偶
- 雌性不一定能直接觀察雄性的 immune system，但可能透過外觀性狀取得相關資訊

#### 蝙蝠俠原則 (?)
- Bateman's principle，通常代表 **"在許多物種中，雄性的繁殖成功差異通常比雌性更大"**
- 他在研究果蠅生活史時，發現...
   - 雄性與越多雌性交配，通常能產生越多後代。
   - 雌性與一隻雄性交配後，通常已經能獲得足夠的精子，額外交配不一定能大幅增加後代數量
- 也就是說雄性的 reproductive success 對 mating opportunities 通常更敏感

> [!Tip]
> 想像下，男生跟女生，誰更容易 "一輩子" 沒有孩子? 🤔

- 當然，不是所有的生物都符合 Bateman's principle
   - 某些魚類由雄性負責育幼，雌性可能競爭雄性。
   - Pipefish (海龍、海馬近親)中，雄性具有育幼囊，繁殖投資可能反轉
   - 某些物種的雌性也會與多個雄性交配，且雌性繁殖成功的變異可能很大

> [!Tip]
> - 通常來說，生殖成功率在個體間差異越大，競爭越強，而蝙蝠俠認為，經典情況往往是...
> 
> $$V(RS_{\text{male}})>V(RS_{\text{female}})$$

#### 性的決定方式
- 決定性別的方式似乎可以分成三大類: 
   - 性染色體 (XY or ZW)
   - 環境影響 (例如溫度)
   - 單倍或是雙倍體 (單倍為熊，雙倍為雌)
- XY 為哺乳類常見的性決定方式 (除了鴨嘴獸?)
- 果蠅也是 (WTF)
- ZW 是多數鳥類，以及部分爬蟲類用的方式
- 一些爬蟲類，例如鱷魚或是烏龜，受環境影響
- 例如: 
   - 較低溫度可能產生較多雄性
   - 較高溫度可能產生較多雌性

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/sex_determination_in_different_animals_1204.png)

#### sex ratio
- 這東西可以用Fisher's principle (費雪原則) 來解釋，該理論認為: 

> [!Tip]
> - 雄雌在群體的比例往往類似，也就是1:1

- 假設一個族群有...
  - 90 隻雄性
  - 10 隻雌性
- 這時候會發生什麼事? 
- 由於雌性數量較少，每隻雌性平均可以獲得更多雄性的交配競爭與配偶選擇機會
- 相反地，雄性數量很多，並不是每隻雄性都能成功交配。
   - 雌性比較稀少，平均 reproductive value 較高
   - 雄性比較常見，平均 reproductive value 較低
- 這個時候 ! 如果某些親代遺傳上傾向產生雌性後代 (可能是特殊的mutation)，那麼這些親代可能獲得較高的繁殖回報
- 於是，產生雌性的遺傳傾向就可能受到自然選擇而增加

> [!Note]
> - 反之，如果雄性過少，如果某些突變偏好雄性，就有更高的 fitness 
> - 也就是說，自然選擇會傾向增加稀有性別的比例

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/Fisher's_principle_affect_sex_ratio_1204.png)

#### 為啥會有female bias? 
- Local Mate Competition 可能是原因之一
- 以無花果小蜂的 life cycle 為例...
   - 雌性榕小蜂進入 fig (aka 無花果的隱頭花序)
   - 雌蜂替花朵授粉，並在部分花中產卵
   - 幼蟲在 fig 裡面發育。
   - 雄性會在花中先羽化，並在 fig 內與其他雄性競爭 (家庭內鬥??)
   - 雌性羽化後，與競爭成功的雄性交配
   - 雌性帶著花粉離開，尋找下一個 fig

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/overall_life_cycle_of_fig_wasp.png)

> [!Tip]
> - 發現了嗎? 只有雌性才會出花，雄性就是死在花裡
> - 如果說雌性的比例比雄性多，競爭會變少，而子代數量會增加 (因為雌性變多)
> - 如果foundress只有一隻，那何苦打的不相上下 💀

### why sex, tho? 😏
#### apomixis
- 無融合生殖是植物在不經過正常減數分裂與受精的情況下，產生種子的生殖方式
- aka: **植物可以不經過 sperm 和 egg 的融合，直接產生下一代**
- 通常是來自於Maternal tissue/unreduced egg
- 它們都是2n，這時還沒減數分裂，但是他也可以變成胚胎 (好扯)

> [!Important]
> ##### Sporophytic apomixis
> - 也就是孢子體無融合生殖
> - 通常是**胚珠周圍的體細胞 (對，不需要胚珠 !!)**
> - 例如 nucellus 或 integument cells，直接發育成 embryo
> - 所以同一顆種子裡可能出現多個 embryos。這種現象也被稱為 Polyembryony

#### 為甚麼無性生殖還是存在
- 一方面不需要必須找partner，同時也不易傳播疾病 (STD)
- 同時，傳播子代速度也更快，很快就能occupy一個niche
- 還有一個重點，就是保留基因: 
   - 假設一株植物已經適應某個環境，具有很好的 genetic combination
   - 如果透過正常有性生殖，Meiosis 會發生 recombination
   - 同時，Offspring 會重新組合 parental alleles
   - 後代的基因型會產生變異。
- 但 apomixis 可以大幅保留母本的基因組合

> [!Note]
> - 當然代價就是...
>    - genetic variation 通常較低
>    - 不容易透過 recombination，產生新的 allele combinations
>    - 面對環境改變時，可能缺少有利的遺傳變異

### 那有性生殖有啥好處
#### Red Queen hypothesis
- 主打一個 "你跑我也要跑" 的概念
- 紅皇后對艾莉絲說: 

> [!Tip]
> - It takes all the running you can do, to keep in the same place.
> - 你必須不斷奔跑，才能維持在原地

- 個體需要不斷演化，才能 "維持它原本的適應性"，因為，他們身上的寄生蟲也會演化!!
- 假設某種昆蟲具有基因型 A，可以抵抗某種寄生蟲。一開始...
   - Host A: 具有抗感染能力。
   - Parasite: 還不太能感染 Host A
- 所以 A 在族群中具有優勢
- 但是，寄生蟲也會演化。經過幾代後，某些寄生蟲出現了能感染 Host A 的突變
- 於是原本具有優勢的 Host A，突然變得容易受到感染。
- 宿主如果要維持原本的適應度，必須演化新的 resistance

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/the_law_and_order_arms_race_image_1204.png)

#### Muller's ratchet
> [!Tip] 
> - 在有限大小的無性生殖族群中，有害突變可能逐漸累積，而且很難透過自然選擇恢復原本的狀態

- 假設族群中的個體具有不同數量的有害突變...

|Genotype class|有害突變數量|
|---|---|
|Class 0|0|
|Class 1|1|
|Class 2|2|
|Class 3|3|

- 其中 Class 0 是 Least-loaded class，也就是有害突變最少的族群
- 自然選擇通常會 favor 有害突變較少的個體。所以 Class 0 通常具有較高 fitness
- 但問題是... 如果這個族群很小，Class 0 的個體可能因為 genetic drift 而剛好全部死亡 (oops)
- 如果該族群只會無性生殖，無性生殖主要是複製既有基因組
- 新的突變大多不會剛好把已經累積的有害突變全部修復
- 基因池裡面的突變就容易累積...

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/simple_model_for_Muller%E2%80%99s_ratchet_theory_1204.png)

#### Clonal interference
- 想像一個無性生殖族群，現在出現兩個有益突變...
  - Clone A: 具有 beneficial mutation A
  - Clone B: 具有 beneficial mutation B
- 而且兩個突變都能提高 fitness
- 但是，它們出現在不同個體身上
- 如果是無性生殖，就會變成 "有你沒有我，有我沒有你"，最後必死一個

> [!Tip]
> - Q: 幹嘛不A + B，好上加好?
> - A: 那前提是你有互換啊 !! 💀

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/model_of_clonal_interference_1204.png)

#### Ruby-in-the-rubbish effect
- 垃圾中的紅寶石效應 (?)
- 假設某個個體剛好產生了一個有益突變 $A$ ，但是它的 genome 同時帶有兩個有害突變：

$$A + d_1 + d_2$$

- 其中: 
  - $A$ : Beneficial mutation
  - $d_1,d_2$ : Deleterious mutations
- 雖然 A 能提高 fitness，但整體基因組可能因為 $d_1,d_2$ 而具有較低 fitness
- 結果自然選擇可能連同有益突變 A 一起淘汰

> [!Tip]
> - A gene: X你他媽這些拖後腿的 🙂

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/The_loss_of_beneficial_mutation_as_the_result_of_their_linkage_to_deleterious_mutation_1204.png)

#### 結論... 🐱
- 因此，以剛剛的紅皇后跟穆勒棘輪假說，如果我們要讓基因池有辦法更頻繁汰換基因，就需要有recombination

---

## chapter 12
### 前情提要
- 動物之間有所謂的四種關係，這些關係就是base on 適應度來看
  - mutualistic (互利)
  - altruistic (利他)
  - selfish (自私)
  - spiteful (互害)

#### slime mold
- 有些 slime mold 個體會犧牲自己的繁殖機會，讓其他個體成功繁殖
- Dictyostelium discoideum 是一種 cellular slime mold（細胞性黏菌）
- 平常食物充足時，它們是獨立生活的 amoebae（變形蟲），各自攝取細菌、分裂繁殖
- 但當食物不足時，事情就變得很有趣：
   - 大量 amoebae 開始聚集
   - 形成一個多細胞樣的聚集體
   - 聚集體形成 slug-like structure
   - 最後形成 fruiting body

> [!Note]
> - 有些個體分化成 stalk cells，放棄直接產生孢子的機會，轉而幫助其他個體的 spores 成功散播

#### 自私鬼突變
- 正常個體（cooperator）：參與形成 stalk，犧牲自己的繁殖機會。
- Cheater：較容易成為 spore producer，取得較高的直接繁殖利益。
- 當兩者混合時，cheater 可以利用其他個體付出的成本，讓自己得到更多繁殖機會
- 因此，在特定實驗條件下，cheater 的相對 fitness 較高，頻率就會逐代增加

> [!Important]
> ##### group selection
> - but... Cheater 並不是自己能獨立完成所有事情
> - 它需要其他個體提供 stalk，才能讓 fruiting body 成功形成並有效散播 spores
> - 如果大家都變成 cheater，最後連 cheater 自己也失去繁殖利益

#### Long-tailed manakins

> [!Tip]
> - **為什麼一隻雄鳥願意幫另一隻雄鳥求偶，卻不一定能自己得到交配機會？**

- 這種鳥的雄鳥會進行非常特殊的合作求偶展示（cooperative courtship display）。
- 通常由兩隻雄鳥組成合作搭檔：
  - **Alpha male**：地位較高，通常是主要的交配者
  - **Beta male**：協助 alpha male 完成求偶展示，但自己通常不會得到交配機會
- Beta male 看起來很像在做白工，對吧？😂
- 但是想像一下...
  - 年輕雄鳥先以 beta male 的身分加入展示
  - 它協助較高地位的 alpha male 求偶
  - 隨著時間推移，原本的 beta male 可能逐漸取得更高的社會地位 (可能要十幾年)
  - 最後成為 alpha male，得到自己的交配機會
- 這種從低地位逐步取得高地位的過程，就是這個例子中 **leapfrogging** 的核心概念

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/refs/heads/main/cooperative_courtship_of_Long-tailed_manakins_1204.jfif)

#### 互惠
- 假設 A 和 B 只會互動一次，而且之後不會再見面
- A 有兩個選擇...
   - Cooperate：付出成本 $c$ ，讓 B 得到利益 $b$
   - Defect：不付出成本，自己保留資源
- 如果 A 不會再遇到 B，也沒有其他間接利益，那麼 Defecting 的 A 不必付出成本，卻可能取得相同甚至更多利益
- 因此，在這種情境下，selfish behaviour 可能比較有利
- 但如果 A 和 B 會不斷遇見呢？這時候情況就不一樣了。

> [!Note]
> - 假設 A 今天幫助 B，B 下次也可能幫助 A
> 這就是 **Reciprocal altruism** 的概念 🐱

#### Game Theory
- A 和 B 是兩個被逮捕的囚犯，各自有兩個選擇...
  - **Confess**：背叛對方
  - **Remain silent**：合作，不出賣對方

| A 的選擇 | B 的選擇 | A 的刑期 | B 的刑期 |
| --- | --- | --- | --- |
| Confess | Confess | 5 年 | 5 年 |
| Confess | Silent | 0 年 | 20 年 |
| Silent | Confess | 20 年 | 0 年 |
| Silent | Silent | 1 年 | 1 年 |

> [!Tip]
> - 請問你會confess還是silent?? 🤣🤣
> - Ans: **兩個人最後都會選擇坦白**

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/game_theory--take_prisoner's_dilemma_for_example_1204.png)

### Kin selection
> [!Tip]
> - Q: 如果自然選擇偏好讓個體增加自己的繁殖成功率，那為什麼有些生物會幫助其他個體繁殖，甚至犧牲自己的繁殖機會？
> - A: **自己的基因，不一定只能透過自己繁殖來傳遞** 😏

- Kin selection 指的是自然選擇透過影響個體對親屬的行為，使得某些能增加親屬繁殖成功率的性狀受到選擇
  - Ground squirrels 發出 alarm calls，警告附近親屬有掠食者
  - Meerkats 擔任 sentinel，警戒掠食者
  - Honeybee workers 幫助蜂后照顧幼蟲，而不是自己繁殖
- 這些行為可能讓行為者付出代價，卻使親屬獲益
- Hamilton 指出，可以透過幫助親屬繁殖，間接增加自己基因的傳遞...

$$\boxed{\text{Inclusive fitness} =\text{Direct fitness}+\text{Indirect fitness}}$$

- W. D. Hamilton 在 1964 年提出著名的 Hamilton's rule：

$$\boxed{rb>c}$$



| Symbol | Meaning |
| --- | --- |
| $r$ | Coefficient of relatedness，親緣係數 |
| $b$ | Benefit to recipient，受益者得到的繁殖利益 |
| $c$ | Cost to actor，行為者付出的繁殖成本 |

如果 $rb>c$ ，那麼在簡化模型中，**這種 altruistic behaviour 就可能受到自然選擇支持**

#### 親緣係數到底怎麼算
- 在一般 diploid 生物中...

| Relationship | Relatedness $r$ |
| --- | --- |
| Parent ↔ offspring | 0.5 |
| Full siblings | 0.5 |
| Half siblings | 0.25 |
| Grandparent ↔ grandchild | 0.25 |
| Uncle/aunt ↔ nephew/niece | 0.25 |
| First cousins | 0.125 |

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/coefficient_of_relationship_between_parents_and_offspring_1204.png)

#### wild turkeys
> [!Tip]
> - **一隻繁殖地位較低的雄火雞（subordinate），為什麼願意幫助另一隻雄火雞（dominant）繁殖?** 🤔

- 圖中比較兩種情況...
  - **Dominant**：雄火雞有 subordinate 協助，fitness 約為 7
  - **Solo**：雄火雞獨自活動，fitness 約為 0.9
- 兩者的差距就是 subordinate 的協助帶來的繁殖利益

$$B=7-0.9=6.1$$

- 也就是說，subordinate 的協助讓 dominant 的 fitness 從約 0.9 提升至 7
- 右邊的圖片顯示，兩隻雄火雞的 relatedness

$$r=0.42$$

- 代表兩者具有相當程度的親緣關係
- Subordinate 幫助 dominant 增加繁殖成功率，因此 **dominant 產生的後代，也有一部分攜帶 subordinate 所共享的基因**
- 這就是 **Indirect fitness**，根據 Hamilton's rule 的計算...

$$rB=0.42\times 6.1\approx 2.6$$

- 所以 subordinate 雖然沒有直接繁殖多少後代，卻**透過 dominant 的繁殖獲得約 2.6 的 indirect fitness**

> [!Important]
> - 細菌也可以互相合作，例如透過 siderophore 來吸收鐵離子時，**合作者會將siderophore釋放到環境中** 😏

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/subordinate_wild_turkey_gain_indirect_fitness_from_helping_dominant_1204.png)

### sexual conflict
> [!Tip]
> - **一種性狀如果能提高某一性別的 fitness，卻降低另一性別的 fitness，那麼兩性可能受到方向相反的選擇壓力**

- *Cimex lectularius* ，屬於半翅目，牠們會躲在床墊縫隙、家具裂縫裡，夜間出來吸食人類或其他動物的血液
- **Traumatic insemination**: 雄性床蝨不是透過雌性正常的生殖開口進行授精，而是用特化的生殖構造刺穿雌性腹部體壁，將精子注入體內
- 這種方式會**造成雌性受傷**，可能增加感染風險，也會帶來生理成本

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/Traumatic-Insemination-in-bed-bugs_1204.png)

- 雌性床蝨演化出稱為 **Spermalege** 的特殊組織
- 它位於腹部，可以承受創傷性授精造成的傷害，減少精子注入對身體的損害
- antagonistic coevolution (拮抗性共同演化)
  - 雄性演化出更有效的授精策略
  - 雌性演化出降低傷害的防禦構造
  - 雄性與雌性之間持續產生不同方向的選擇壓力

#### Infanticide
##### Non-offspring infanticide
- 也就是 "殺別人家孩子"，獅子就是其中一個例子
  - 新的雄獅接管一個獅群
  - 殺死前任雄獅留下的幼獅
  - 雌獅停止哺乳後，較早重新進入繁殖週期
  - 新雄獅因此有機會繁殖自己的後代
- 這可以受到 **Sexual selection** 支持，因為雄性透過消除競爭者的後代，增加自己在有限繁殖時間內留下後代的機會

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/a-male-lion-killing-a-cub-ndutu-tanzania_1204.jpg)

##### Filial infanticide
- 也就是 "殺自己家孩子"
- 可能的情境包括
  - **Resource limitation**：食物不足
  - **Poor offspring viability**：幼體存活機率很低
  - **Parental condition**：親代自身狀況不佳
  - **Reproductive adjustment**：在某些物種中，親代可能透過終止目前的繁殖投入，重新投入未來繁殖。
- 這些行為可能與 **parental investment theory** 有關

#### Siblicide
- 也就是 "殺兄弟姊妹"
- Boobies 屬於鰹鳥，一些物種的它們，**父母要生兩顆蛋**

> [!Tip]
> - 如果 B-chick 幾乎注定會被 A-chick 殺死，那為什麼親鳥還要產下第二顆蛋？

- 其中一個經典解釋是**保險蛋假說**
  - 第一顆蛋正常孵化，A-chick 健康成長
  - 第二顆蛋孵化成 B-chick，最後被 A-chick 殺死
  - 但如果第一顆蛋沒有孵化，或 A-chick 早期死亡，B-chick 就可能成為唯一存活的幼鳥
- 所以第二顆蛋的功能有點像**繁殖上的備援方案**

> [!Note]
> - Nazca booby 的雙雛巢中，約 99.95% 在離巢前會減少到一隻幼鳥 😭

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/image_of_nazca-booby_1204.jpg)

#### Eusociality
- **真社會性**，是指某些動物形成高度整合的社會群體，並具有三個經典特徵。
  - **① Cooperative brood care**: 群體成員共同照顧幼體，不只照顧自己的 offspring
  - **② Reproductive division of labor**: 部分個體負責繁殖，其他個體主要負責照顧群體
  - **③ Overlapping generations**: 不同世代的成員同時生活在同一個群體中
- 在典型的單次交配 haplodiploid 系統中: 

| Relationship | Relatedness |
| --- | --- |
| Sister ↔ Sister | 0.75 |
| Worker → Brother | 0.25 |
| Worker → Daughter | 0.50 |

- 因此，工蜂可能透過照顧姐妹，取得相當高的 indirect fitness

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/altruism_Kin_selection_and_selfishness_in_honey_bee_1204.png)

#### 分離偏差
> [!Tip]
> - **正常情況下應該 50:50，結果某個 allele 偷偷提高了自己的勝率** 💀

- **Segregation distortion**: 在遺傳時，某個 allele 或 chromosome 被傳遞到下一代的機率，偏離了孟德爾遺傳預期的比例
- 形成 gametes 時，正常情況下...
  - 50% 帶有 allele A
  - 50% 帶有 allele a
    
$$P(A)=P(a)=0.5$$

- 假設 allele A 能讓自己更容易進入 gametes，或讓攜帶 a 的 gametes 比較容易失敗
- 最後可能變成...

$$P(A)=0.8,\quad P(a)=0.2$$

##### ① Meiotic drive
- 某些 genetic elements 能操縱 meiosis，使自己比預期更容易被傳遞。例如在雌性生物的 meiosis 中: 
  - 一個卵細胞通常只保留一套染色體
  - 其他染色體會進入 polar bodies
  - 某些 selfish genetic elements 能偏向進入卵細胞，而不是極體
- 結果就是它們獲得超過 50% 的傳遞機率 (哈哈哈哈 🙂)

##### ② Gamete killing
- 某些 allele 會造成不攜帶自己的 gametes 死亡或失去功能，例如...
  - A allele 產生某種毒性因子
  - 同時攜帶 A 的 gametes 具有抵抗能力
  - 不攜帶 A 的 gametes 被破壞
- 最後 A 就更容易傳遞給下一代

##### ③ Chromosome drive
- 某些染色體或染色體區域能利用特殊機制，提高自己的遺傳傳遞率。
- 例如某些物種的 meiotic drive systems，會造成特定性染色體或染色體區域過度傳遞
- 中心粒的DNA序列與其結合的蛋白質，會影響染色體向兩極移動的速度

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/example_of_segregation_distortion_1204.png)

#### transposon
- **本身就是非常典型的 selfish genetic elements** (自私的哩 🙂)
- Transposons 不一定能提高宿主的 fitness，但它們能夠在宿主的 genome 裡複製、移動，增加自己的拷貝數。它們的演化利益不一定與宿主一致
- 這些傢伙占了身體一半以上的genome，可以說是非常寄生鬼了

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/Alu_transposon_fluorescein_in_green_1204.png)

---

## chapter 13
### 共演化
- coevolution
- 相互作用的物種之間，由於彼此的施加自然選擇壓力，發生了互惠的遺傳變化
- 這相互作用的性質跟強度，可能因為基因型、環境條件、物種相互作用被第三方物種影響而異


#### 攻防戰
- 主角是 **松樹、紅松鼠 (Red squirrel) 和 Clark's nutcracker (克拉克星鴉)**
  - **Red squirrel**: 紅松鼠會取食松果中的種子，是松樹重要的 seed predator
  - **Clark's nutcracker**: 克拉克星鴉會取食松樹種子，種子可能因為糞便傳播萌發
- 兩種動物與松樹的互動不完全相同
  - 松鼠主要是種子掠食者
  - Clark's nutcracker 既是種子消費者，也可能是種子散播者
- **有沒有松鼠，球果長得不一樣**，有松鼠的地區，球果傾向更寬、更重、更厚的鱗片、較少的種子、較厚的種皮
- 這些特徵可能讓松鼠更難取得種子，屬於可能的防禦性適應

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/cone_variety_due_to_coevolution_with_presence_of_squirrel_and_nutcracker_1205.png)

#### 過程
- 可以分成三種: 
  - **specific coevolution**: 物種跟物種之間，trait 之間的變化會呈現平行移動
  - **diffuse coevolution**: 好幾個物種再一起，三種以上，它們之間的關係並未獨立
  - **escape-and-radiate coevolution**: 物種間因為獵物而產生防禦機制，但是這種防禦機制長像有所不同，導致輻射演化，不同物種的子代往不同方向發展

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/different_types_of_coevolution_1205.png)

### 獵物跟獵人
- 也就是所謂的enemies and victum，可以分成: 
  - **predator and prey**: 例如蜘蛛跟蒼蠅
  - **parasite and host**: 例如彩釉吸蟲跟蝸牛
  - **gerbivore and plants**: 例如蝗蟲跟玉米
- 這個關係通常較不穩定，因為敵人可能把受害者吃死了，自己也會滅絕
- 這種關係只有在兩邊呈現穩定的動態平衡時，才可存在
- 大部分的 "獵物跟獵人" 都會經歷共演化

#### 演化關係
- 可以用上次提到的 "紅皇后假說" 去形容
- 每個物種都要跑，才可以停留在原地
- 也就是要不斷演化，才可以 "生存"，這關係可以利用升級 (也就是軍備競賽)，或是擺盪 (oscillation)

#### 象鼻蟲跟日本山茶
- 植物的防禦方式
  - **Pericarp**：果皮，也就是果實外層的組織
  - Pericarp 越厚，昆蟲越難穿透果實並取得內部資源
- 象鼻蟲的適應方式
  - **Rostrum**：象鼻蟲延長的口器，像一支鑽孔工具。
  - Rostrum 越長，理論上越能穿透較厚的果皮。
- 所以雙方有不同的選擇壓力...

| Plant | Weevil |
| --- | --- |
| 增加 pericarp thickness | 增加 rostrum length |
| 防止昆蟲取食或產卵 | 穿透植物組織 |
| Defense | Counter-adaptation |

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/rostrum_length_compares_to_pericarp_thickness.png)

#### 蠑螈跟帶蛇
- 獵物進化出防禦機制，這有時會讓獵人也同樣危險
- 例如，蠑螈可能帶有河豚毒素 (tetrodotoxin)，如果是蛇的話，可能因此而中毒
- 因此，蛇也在共演化途中，進化出了對河豚毒素產生抗性
- 有些族群中，一些蛇類對河豚毒素的抗性，甚至更高

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/coevolution_between_newts_and_snakes_1205.png)

#### oscillations
> [!Tip]
> - **兩個物種的性狀或族群頻率，隨著彼此施加的選擇壓力而反覆上升、下降** 🐱

- **brood parasitism**: 
  - 雌性杜鵑將自己的蛋產在其他鳥類的巢中
  - 宿主鳥 (host) 負責孵蛋
  - 杜鵑幼鳥孵化後，有些種類會把宿主的蛋或幼鳥推出巢外
  - 宿主父母便把資源集中用來餵養杜鵑幼鳥
- 杜鵑不用自己築巢、孵蛋或餵養幼鳥，直接把育幼工作外包了 🙂

> [!Note]
> - 因此，需要演化出與宿主鳥蛋外觀相似的 eggs，降低被辨識的機率
> - 你長怎樣，我就長怎樣，所以你變大，我也會偏向變大為演化方向

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/the_size_of_eggs_between_different_species_of_cuckoo_and_its_hosts_1205.png)

### 擬態
- Mimicry，屬於一種趨同演化，會相互模仿各自的樣子

#### Batesian mimicry
- **一個無害或可食用的物種，模仿一個具有防禦能力的物種**，角色包含....
  - Model：具有防禦能力的物種
  - Mimic：模仿 model 的物種
  - Predator：掠食者
- 例如...
  - Model：具有毒性或難吃的蝴蝶
  - Mimic：無毒、可食用，但外觀相似的蝴蝶
  - Predator：曾經學會避開這種警戒色的鳥類
- 掠食者看到 mimic，以為牠是有毒的 model，因此不攻擊

#### Müllerian mimicry
- **兩種或多種本身具有防禦能力的物種，演化出相似的警戒外觀。**
- 例如不同種類的 Heliconius butterflies。假設...
  - Species A 有毒或難吃
  - Species B 也有毒或難吃
  - 兩者具有相似的 wing pattern
- 掠食者只需要學習一次，就能辨識多個具有防禦能力的物種
- 這對雙方都有好處

| 選項 | Batesian | Müllerian |
| --- | --- | --- |
| Model | 有防禦能力 | 有防禦能力 |
| Mimic | 通常無防禦能力 | 也有防禦能力 |
| 誰受益？ | Mimic 主要獲益 | 多個物種共同獲益 |
| 核心機制 | 欺騙掠食者 | 共同強化警戒訊號 |

### 害蟲跟寄生者
#### Plants & herbivores
> [!Tip]
> - **植物增加化學防禦，是否真的能降低 herbivory? 代價又是什麼?**

- Milkweed (馬利筋屬植物)，而昆蟲是取食它的幼蟲，圖中列出兩種化學物質：
  - **Bergapten**
  - **Sphondin**
- 它們屬於 furanocoumarins (呋喃香豆素)，是一類植物次級代謝物
- 這類化合物可能具有防禦功能，例如干擾植食性昆蟲的生理功能
- 另外，圖中的植物還有一個很重要的防禦系統: **Latex**
  - 當昆蟲咬傷植物組織時，乳汁可能流出，黏住昆蟲的口器、阻礙昆蟲取食、或是攜帶具有生物活性的化學物質
  - 植物的防禦不只有 chemical compounds，也包含物理性與機械性的防禦效果

$$\text{Latex production}\uparrow \quad \Rightarrow \quad \text{Herbivore abundance}\downarrow$$

- 這表示乳汁產量較高的植物，其植食性動物豐度通常較低

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/coevolution_between_milkweed_and_herbivores_1205.png)

#### 寄生
- 研究者利用沉積物中的不同年代樣本，試圖重建過去、現在與未來的宿主－寄生者互動
- Decaestecker 等人在 2007 年[發表於 Nature 的論文](https://www.nature.com/articles/nature06291)
- 研究者真的從湖底沉積物中取回過去的宿主和寄生者，讓它們在實驗室重新相遇！
- 研究者從池塘取出 sediment cores，沉積物會隨時間逐層堆積：
  - 深層 sediment：比較古老
  - 淺層 sediment：比較近期
- Daphnia 會產生能夠休眠的卵，而寄生者也能留下休眠的感染階段，所以研究者可以...
  - 從不同年代的沉積層取出 Daphnia 的休眠卵
  - 讓卵孵化，取得不同年代的 Daphnia clones
  - 從不同年代的沉積層取得 *Pasteuria* isolates
  - 在實驗室讓不同年代的宿主與寄生者互相感染

> [!Important]
> - 實驗表示寄生者對當代宿主具有較高的感染能力
> - 為什麼？因為寄生者可能逐漸適應當時常見的宿主 genotype 😏

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/parasite-host_interaction_between_Daphnia_and_Pasteuria_1205.png)


### Mutualism
- 一種對其一物種，或是兩個物種都有好處的關係
- 例如，絲蘭蛾，在絲蘭 (Yuccas) 身上下蛋，而絲蘭透過蛾幫忙授粉

#### Moegistorhynchus longirostris
- 屬於 Nemestrinidae（長吻蠅科）。而牠互動的植物是南非的鳶尾科植物 *Lapeirousia anceps*
- 這是一個非常經典的植物與授粉者共同演化案例，甚至被稱為 **Darwin's race（達爾文競賽）**
- **Proboscis（吻部）可以非常長，達到數十毫米**，牠利用這個構造深入花朵，吸取藏在花筒底部的 nectar
- 而植物也有自己的特殊構造：**Floral tube（花筒）非常長**
- 這兩個物種的形態剛好形成一場演化上的競爭

> [!Tip]
> - 如果昆蟲的吻部比花筒還長，就可能發生另一件事.... 牠能夠直接吸取 nectar，卻不一定會充分接觸花朵的生殖構造 🤣

- 圖中呈現正相關：

$$\text{Proboscis length}\uparrow \Rightarrow \text{Nectar consumption}\uparrow$$

- 吻部越長的長吻蠅，平均能取得更多 nectar，**較長的 proboscis 可能受到正向的 directional selection**
- 同時: 

$$\text{Floral tube length}\uparrow \Rightarrow \text{Pollen deposition}\uparrow$$

- 花筒越長的植物，平均得到的花粉沉積量越高，**較長的 floral tube 也可能受到正向的 directional selection**

> [!Note]
> - 最後: **一起變長~** 🙂

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/Nemestrinidae_and_flower_Lapeirousia_anceps_1205.png)

#### 種間競爭
- **Interspecific competition** 指的是不同物種因為需要相同的 limiting resources，而使彼此的 fitness 受到負面影響

> [!Note]
> - 例如兩種鳥吃相同的種子、兩種植物爭奪陽光，或不同掠食者競爭相同獵物

##### 競爭排除
- 如果兩個物種長期使用完全相同的資源，而且生態需求高度重疊，其中一個物種可能**逐漸排除另一個**
- 這就是 **Competitive Exclusion Principle (競爭排除原理)**，也稱 **Gause's principle**

##### 各分東西
- **Resource partitioning (資源分割)** 是競爭排除的另一種可能結果
- 當兩個物種**開始使用不同資源，或在不同時間、空間活動**，就能降低 niche overlap

#### 性狀置換
- 當兩個物種在同一地區共存，而且競爭激烈時，自然選擇可能使牠們的性狀逐漸分化
- 例如兩種鳥原本具有相似的 beak size...
  - Species A 擅長取食小型種子
  - Species B 擅長取食大型種子
- 當兩者共存時，競爭可能促使牠們的喙大小進一步分化
- 這種現象稱為 **Character displacement**

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/character_displacement_in_beak_length_1205.png)

#### 更多例子
> [!Tip]
> - 不同肉食動物的犬齒（canine teeth）大小差異，可能反映牠們平均捕食的獵物大小不同

- 一般而言
  - 較大的犬齒可能有助於處理較大型、較難制服的獵物
  - 較小的犬齒可能適合捕捉和處理較小型的獵物
- 因此，犬齒尺寸可以作為研究食性分化的形態學線索
- 圖中比較三種鼬類...
  - *Mustela nivalis*：Least weasel
  - *Mustela erminea*：Stoat / Ermine
  - *Mustela frenata*：Long-tailed weasel
- 而且分別比較了 Alaska 和 Minnesota 的族群，在兩個地區，都能看到幾個趨勢...
  - 同一物種中，雄性的 upper canine diameter 通常比雌性大
  - 不同物種之間，犬齒尺寸也有差異
  - Minnesota 的三種鼬類呈現較明顯的尺寸分化

> [!Tip]
> - 即使是同一地區的近緣物種，牠們的形態也可能有所分化

##### 其他肉食動物的比較

| Species | 中文名稱 |
| --- | --- |
| _Vormela peregusna_ | 大理石鼬 |
| _Martes foina_ | 石貂  |
| _Herpestes ichneumon_ | 埃及獴 |
| _Meles meles_ | 歐洲獾 |
| _Mellivora capensis_ | 蜜獾  |

- 整體趨勢是不同物種具有不同的犬齒尺寸，而且雄性通常大於雌性
- 例如蜜獾的犬齒尺寸明顯大於圖中其他物種
- 這些差異可能反映牠們在獵物大小、捕食方式與生態角色上的差異

> [!Note]
> - **這跟 Interspecific competition 有什麼關係？**
>   - 假設兩種肉食動物生活在同一個地區，牠們便能減少對相同獵物資源的競爭
>   - 這稱為 **Resource partitioning** 😏

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/comparison_of_canine_teeth_in_different_Mustela_and_other_carnivores_1205.png)

## chapter 14
### Genome evolution
- 這張圖是 **葉綠體基因組圖譜**，更精確地說，是一張環狀葉綠體 DNA 的基因組結構圖
- 這張圖內圈標出了四個區域：
  - **LSC**: 大型單拷貝區域。
  - **SSC**: 小型單拷貝區域。
  - **IRa and IRb**: 兩段方向相反、序列高度相似的重複區域。
- 典型的葉綠體基因組具有：

$$LSC + SSC + IRa + IRb$$

- IR 區域會包含部分重複的基因，因此這些基因可能各有兩個拷貝。
- 左下角的 legend 用顏色區分不同功能的基因。

| Gene category | 主要功能 |
| --- | --- |
| Photosystem I | 光系統 I，例如 _psa_ genes |
| Photosystem II | 光系統 II，例如 _psb_ genes |
| Cytochrome b/f complex | 電子傳遞，例如 _pet_ genes |
| ATP synthase | ATP 合成，例如 _atp_ genes |
| NADH dehydrogenase | 電子傳遞相關，例如 _ndh_ genes |
| Rubisco large subunit | 固碳，例如 _rbcL_ |
| RNA polymerase | RNA transcription |
| Ribosomal proteins | 蛋白質合成，例如 _rpl_、_rps_ |
| tRNAs | 攜帶胺基酸的轉運 RNA |
| rRNAs | 核糖體 RNA |

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/Orobanche_chloroplast_DNA_1208.png)

#### DNA sequence duplication
##### Unequal crossing over
- 正常的 crossing over 發生在 meiosis prophase I
  - Homologous chromosomes 配對
  - Non-sister chromatids 發生 DNA exchange
  - 形成 recombinant chromosomes
- 但如果兩條染色體的相似序列沒有正確對齊，就可能發生 **misalignment (錯位配對)**
- 結果：
  - 一條染色體發生 duplication
  - 另一條染色體發生 deletion
    
![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/unequal_crossing_over_1208.png)

##### 複製滑移
- 如果 DNA 中存在重複序列，例如：

```text
ATG ATG ATG ATG
```

- 複製過程中，template strand 和新合成的 strand 可能發生錯位
- 如果 loop 位於新合成的 strand，後續複製可能造成重複單位增加
- 同時，如果 loop 位於 template strand，則新 DNA 可能少複製一些重複單位，結果可能是：
  - Repeat expansion
  - Repeat contraction

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/replication_slippage_1208.png)

##### Retrotransposition
- 是一種 **copy-and-paste mechanism**
  - **1\. Original DNA sequence**: 基因組中原本存在的 DNA
  - **2\. RNA intermediate**: 產生 RNA copy
  - **3\. New DNA copy**: RNA 被反轉錄成 DNA
  - **4\. New genomic insertion**: 新 DNA 插入基因組的新位置

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/retrotransposition_model_1208.png)

#### copy number variation
- AMY1 編碼的蛋白質是 $\alpha$ -amylase，主要在口腔中分解澱粉（starch）。基本反應：

$$\text{Starch} \xrightarrow{\alpha\text{-amylase}} \text{Smaller carbohydrates}$$

- 因此，AMY1 的 copy number 可能影響唾液中 amylase 的表現量。一般而言：

$$\text{AMY1 copy number}\uparrow \Rightarrow \text{Salivary amylase production}\uparrow$$

- 圖中...
  - 紅色：Low-starch population
  - 藍色：High-starch population
- X-axis 是 diploid gene copy number，也就是兩套染色體加起來的 AMY1 拷貝數

| Population | 圖中的主要分布 |
| --- | --- |
| Biaka（低澱粉飲食） | 約 4–5 copies |
| Japanese（高澱粉飲食） | 約 6–8 copies |

- 而且日本族群有一些個體具有 10 個以上的 copies，最高到圖中的 15

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/AMY1_amylase(digest_starch)_copy_number_variation_in_Japan_and_Biaka_1208.png)

- **人類與黑猩猩之間的 DNA 差異，不只有單一核苷酸的替換，基因重複與基因拷貝數變化也可能造成大量的序列差異**
- 假設祖先只有一份基因：

```text
Ancestor:
Gene A
```

- 發生 duplication：

```text
Descendant:
Gene A ─ Gene A'

```

- 接下來可能發生幾種演化結果：
  - **1\. Nonfunctionalization**: 新拷貝累積有害突變，逐漸失去功能
  - **2\. Subfunctionalization**: 兩個拷貝分別保留祖先基因的部分功能
  - **3\. Neofunctionalization**: 新拷貝累積突變，演化出新的功能
- 所以 gene duplication 不只是增加 DNA 數量，也可能提供新的演化素材

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/gene_dupilcation_and_constriction_in_primate_and_rodent_1208.png)

#### positive selection
- **白臀葉猴，*Pygathrix nemaeus***
- **RNASE1** 編碼的是 Ribonuclease 1，也就是一種能夠分解 RNA 的酵素。它催化的反應可以簡化為：

$$\text{RNA} \xrightarrow{\text{RNase 1}} \text{RNA fragments}$$

- RNA 被分解後，可以進一步釋放核苷酸等產物
- 在一般哺乳動物中，RNASE1 主要與消化系統中的 RNA 分解有關
- 原本的 RNASE1 不需要立刻改變原有功能，因為它仍然可以維持原本的生理角色。但是 RNASE1B 多了一個演化機會
- 它可以累積 amino acid substitutions，逐漸改變蛋白質的性質
- 這就可能走向 **Neofunctionalization (新功能化)**
- 一般解讀：

| dN/dS | 演化意義 |
| --- | --- |
| < 1 | Purifying selection |
| \= 1 | Neutral evolution |
| \> 1 | Positive selection |

- 因此：

$$d_N/d_S=4.03>1$$

- 表示 RNASE1B 的非同義替換相對於同義替換的速率很高
- 這支持 RNASE1B 曾經受到 **Positive selection**

> [!Tip]
> - RNASE1B 的 ribonucleolytic activity 在新的消化環境中得到改善

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/RNASE1B_has_evolved_rapidly_under_positive_selection_1208.png)


#### Jingwei gene
> [!Tip]
> - **Retrotransposition（反轉錄轉座）如何讓原本的基因產生新的拷貝，甚至演化出新的功能**

- 主角是果蠅 (Drosophila)，涉及兩個基因：
  - **Adh**：Alcohol dehydrogenase gene，編碼酒精脫氫酶。
  - **Ymp**：Yellow emperor gene，原本就存在於果蠅基因組中的基因。
- 原本的 Adh 是一個具有 exon 和 intron 的基因。
  - 紫色區域：Adh 的 exons
  - 淺色區域：introns
  - 紅色區域：Adh 的新 stop codon 標示位置
- 接著發生以下事件：
  - 1\. Adh 被 transcription 成 RNA
  - 2\. RNA 經過 splicing，移除 introns
  - 3\. 成熟 RNA 被 reverse transcriptase 反轉錄成 DNA
  - 4\. 新產生的 DNA copy 插入 Ymp gene 的 intron 3
- 這就是 **Retrotransposition**
- 原本的 Ymp gene 部分序列與 Adh-derived sequence 組合，形成新的基因：**jingwei (jgw)**。
  - 前段：來自 Ymp 的 exon
  - 中間：來自 Adh 的序列
  - 後段：部分 Ymp exons 已經退化（degenerate）


> [!Important]
> - 注意一個重要細節：原始 Adh 基因仍然保留在原本的位置，新的 copy 則插入 Ymp。所以它是 copy-and-paste，而不是 cut-and-paste

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/new_gene_in_Drosophila-jingwei_due_to_exon_shuffing_1208.png)

#### 新基因形成的七種分子機制


| 機制  | aka | 核心過程 | 代表案例 |
| --- | --- | --- | --- |
| **Exon shuffling** | 外顯子重組 | 不同基因的 exons 或 protein domains 經 ectopic recombination 重新組合，形成新的基因結構。 | _fucosyltransferase_、_jingwei_、_Tre2_ |
| **Gene duplication** | 基因複製 | 原有基因被複製，兩份基因隨時間累積不同 mutations，可能產生新功能。 | CGB、Cid、_RNASE1B_ |
| **Retroposition** | 反轉錄轉位 | 基因先轉錄成 RNA，再經 reverse transcription 形成 DNA copy，插入基因組的新位置。 | _PGAM3_、_Pgk2_、_PMCHL1_、_PMCHL2_、_Sphinx_ |
| **Mobile element recruitment** | 移動元件招募 | Transposable element（TE）的序列被宿主基因利用，例如提供新的 exon 或 splice sites。 | _HLA-DR-1_、human _DAF_、lungerine mRNA、mNSC1 mRNA |
| **Lateral gene transfer** | 側向基因轉移 | 基因在不同生物個體或物種之間，以非親代至子代的方式水平傳遞。 | Acetylneuraminate lyase、_E. coli mutU_、_mutS_ |
| **Gene fusion / fission** | 基因融合／分裂 | 兩個相鄰基因融合成單一基因，或一個基因分裂成兩個基因。 | Fatty-acid synthesis enzymes、Kua-UEV、Sdic |
| **De novo origination** | 全新起源 | 原本非編碼的 genomic region 演化出 coding region，形成新的蛋白質編碼基因。 | AFPGs、BC1RNA、BC200RNA |

> [!Note]
> - algal nuclear gene psbO 透過水平基因移轉跑到海蛞蝓身上 🐱

### 演化命運
> [!Tip]
> - **Gene duplication 後，兩份基因拷貝可能走向哪些演化命運**

- 三種保留方式的核心差異

| 命運  | Copy A | Copy B | 最終結果 |
| --- | --- | --- | --- |
| Gene dosage | 原本功能 | 原本功能 | 增加產量 |
| Subfunctionalization | 保留部分祖先功能 | 保留其他部分 | 功能分工 |
| Neofunctionalization | 保留祖先功能 | 新功能 | 功能創新 |

<iframe src="https://Jacklyn301.github.io/interaction_chart_with_AI/gene_duplication_interactive.html" width="100%" height="1250px"></iframe>

#### Subfunctionalization

- 最早的共同祖先基因可以追溯到 hemoglobin 和 myoglobin 的共同祖先，約 600–800 Mya。
- 之後發生基因複製與分化
  - 一支演化成 myoglobin。
  - 另一支演化成 hemoglobin 的祖先。
- 接著 hemoglobin 祖先又進一步 duplication，形成：
  - $\alpha$ -globin subfamily
  - $\beta$ -globin subfamily


![image alt](https://raw.githubusercontent.com/Jacklyn301/image_bank/main/evolutionay_phylogeny_tree_of_hemoglobin_and_myoglobin_1015.png)

#### Neofunctionlization
> [!Tip]
> - **原本負責肌肉收縮的離子通道基因，如何被演化成參與產生電訊號的基因？**

- 大約 300 million years ago，硬骨魚類（teleost fish）發生了一次 whole-genome duplication。原本的祖先基因：

$$Scn4a$$

- 複製後形成兩個 paralogs：
  - **Scn4aa**
  - **Scn4ab**
- 兩者原本都編碼 voltage-gated $Na^+$ channel，參與骨骼肌細胞的 action potential
- 後來Scn4aa 在部分魚類的 skeletal muscle 中逐漸 downregulation，相較之下，Scn4ab 保留較高的表現量
- 電魚的 electric organ（電器官）是由肌肉組織演化而來的。
- 這些特化細胞稱為 **electrocytes (電細胞)**，能夠產生電位變化，進而形成 electric organ discharge，在這個過程中：
  - Scn4ab 繼續負責骨骼肌的 $Na^+$ channel 功能
  - Scn4aa 被重新招募（co-opted）到 electric organ 表現
  - Scn4aa 在新的組織環境中參與電訊號的產生
- 因此，Scn4aa 獲得了新的表現位置與生理角色

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/neofunctionlization_of_Scn4aa_gene_1208.png)

#### pseudogene
> [!Tip]
> - **Pseudogene = a DNA sequence resembling a functional gene but having lost its original protein-coding function.**

##### 複製型
- 形成過程：
  - 1\. 原本的 functional gene 發生 gene duplication
  - 2\. 產生兩個 gene copies
  - 3\. 其中一個 copy 累積 loss-of-function mutations
  - 4\. 最後失去原本的功能，成為 pseudogene。
- 這種 pseudogene 通常保留原基因的 exon、intron 結構。

$$ Gene_A \rightarrow Gene_A + Gene_B$$

$$Gene_B \xrightarrow{\text{disabling mutations}} \Psi Gene_B$$

##### 加工型
- 過程：
  - 1\. 原始 DNA gene 被 transcription
  - 2\. 產生 pre-mRNA
  - 3\. Splicing 移除 introns，形成 mature mRNA
  - 4\. Reverse transcriptase 將 mRNA 反轉錄成 cDNA
  - 5\. cDNA 被重新插入 genome (retrotransposition)
    

$$DNA \rightarrow mRNA \rightarrow cDNA \rightarrow \Psi DNA $$

##### 單一型
- 它不是 gene duplication 產生的
- **原本唯一的一份 functional gene，直接累積突變而失去功能。**

$$Gene_A \xrightarrow{\text{mutation}}\Psi Gene_A$$


| 🙂 | Retrogene | Processed pseudogene |
| --- | --- | --- |
| 來源  | mRNA reverse transcription | mRNA reverse transcription |
| Introns | 通常沒有 | 通常沒有 |
| 是否有功能 | 有   | 失去原本的蛋白質編碼功能 |
| 是否可能表現 | 可以  | 也可能轉錄成 RNA |


![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/the_different_type_of_pseudogene_1210.png)

```mermaid
flowchart LR
    A[單一拷貝基因] --> B[基因複製事件]

    B --> C[基因拷貝數變異]
    B --> X[基因剔除]

    C --> D[新功能化<br/>Neofunctionalization]
    C --> E[次功能化<br/>Subfunctionalization]

    D --> F[基因家族形成]
    E --> F

    C --> G[基因刪除]
    C --> H[假基因形成<br/>Pseudogene]

    classDef gene fill:#dceeff,stroke:#4285b4,color:#17324d
    classDef outcome fill:#e4f2df,stroke:#669b55,color:#24451e
    classDef loss fill:#f8e1e1,stroke:#c66,color:#633

    class A,B,C gene
    class D,E,F outcome
    class G,H,X loss
```

### 只有一些codon才會選?
> [!Tip]
> - **既然 synonymous codons（同義密碼子）編碼的是同一個 amino acid，為什麼生物還要偏好某些 codons，而不是隨機使用...** 🤔

- Mutation 並不是完全隨機地發生在所有 nucleotide substitution 上。
  - **G → A**
  - **C → T**
- 這兩種 transition mutations 可能比較常見
- 因此，長期累積下來，genome 的 nucleotide composition 會受到 mutation bias 影響，某些 codons 就會變得比較常見
- 例如，假設某個物種的 genome 比較容易發生 G/C → A/T 的變化，那麼富含 A/T 的 synonymous codons 可能逐漸增加

> [!Note]
> - 這不一定是因為它們比較好，只是 mutation 本身存在偏差

#### 或著是....
- 細胞裡不同 tRNA 的 abundance（豐度）並不相同
  - Codon A 對應的 tRNA 很充足。
  - Codon B 對應的 tRNA 比較稀少。
- 當 ribosome 進行 translation 時，tRNA 必須進入 ribosome，辨識 codon 並加入正確的 amino acid
- 如果某個 codon 對應的 tRNA 比較充足，通常可以讓**翻譯更有效率**

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/variation_on_codon_usage_bias_1210.jpg)

#### odorant receptor
- 研究比較了兩種生態型的埃及斑蚊：
  - **Forest form**：偏好吸食非人類動物的血液（zoophilic）
  - **Domestic form**：逐漸適應人類居住環境，偏好叮咬人類（anthropophilic）
- 研究發現，這種 host preference 的演化與嗅覺受體基因 **Or4** 有密切關係
- Or4 是一種 odorant receptor（氣味受體），能夠辨認人體氣味中的一種揮發性化合物：**Sulcatone**
- 研究發現，不同 Or4 alleles 對 sulcatone 的敏感度不同：
  - 有些 allele 對 sulcatone 高度敏感
  - 有些 allele 的反應比較弱
- 所以...

> [!Note]
> - 在人類偏好的 domestic mosquitoes 中，Or4 的 expression level 高

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/mosquito_preference_for_humans_linked_to_an_odorant_receptor_1210.png)

#### 一種魚類，兩種差別
- 同一種魚類 *Gasterosteus aculeatus*，在不同環境中形成不同的 ecotypes：
  - **Marine population**：生活在海水環境。
  - **Freshwater population**：生活在淡水環境
- 研究者挑選了 64 個具有強烈 marine–freshwater divergence 證據的基因區域

```mermaid
pie
 title genomic basis of adaptive evolution
   "Regulatory" : 26
   "Coding" : 11
   "Probably regulatory" : 27

```


| 選項 | 變異  | 區域  |
| --- | --- | --- |
| egulatory | 26  | 完全位於 non-coding regions |
| Coding | 11  | 包含 protein-coding sequences，而且海水與淡水族群之間有一致的 nonsynonymous substitutions |
| Probably regulatory | 27  | 同時包含 coding 和 non-coding sequences，但沒有發現一致的 marine–freshwater-specific amino acid substitutions |

### 其他重點
> [!Tip]
> - 基因組越大，不代表它擁有越多的 protein-coding sequences。🧬

- 在這張圖中: 
  - **X-axis**：Genome size（Mb），整個基因組的大小
  - **Y-axis**：Coding sequences（Mb），其中真正用於蛋白質編碼的 DNA 長度
- 兩個軸都是 log scale（對數尺度）。圖中的每一個點代表一個生物或基因組

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/genome_size_versus_coding_sequences_1210.png)

- **C-value** 指的是 haploid genome 中的 DNA 含量
- 原本我們可能會預期：

$$\text{Genome size} \propto \text{Organismal complexity}$$

- 但實際上並不成立。例如：
  - 人類的 genome 約 3.2 Gb
  - 某些兩棲類或植物的 genome 可以遠大於人
  - 但這不代表它們的生物複雜度就高於人類

> [!Important]
> - 這就是傳統所稱的 **C-value paradox**


#### Genetic parasites
> [!Tip]
> - AKA 寄生蟲 🙂
> - **在過去約 200 million years 裡，不同轉座子家族分別在什麼時期大量複製、插入 genome？**


| 類型  | 全名  | 特徵  |
| --- | --- | --- |
| Alu | Alu elements | SINE，非自主型 retrotransposon |
| L1  | LINE-1 | LINE，自主型 retrotransposon |
| L2  | LINE-2 | 古老的 LINE family |
| MIR | Mammalian-wide Interspersed Repeats | 古老的 SINE family |
| LTR | Long Terminal Repeat | Retrotransposon |
| DNA | DNA transposons | 透過 DNA 中間形式移動 |

- 假設某個 TE family 在 40 Mya 左右突然大量複製
  - 1\. 原本存在的 TE 開始 retrotransposition
  - 2\. 大量新 copies 插入 genome
  - 3\. 這些 copies 留存在後代的 genome 中
  - 4\. 經過演化，研究者仍然能從序列特徵推估它們的插入年代
- 因此，某個時間點出現高峰，代表該時期有大量這類轉座子插入事件。

> [!Note]
> - 這稱為 **Transposable element activity burst**

- Alu 是 primate genome 裡非常重要的 SINE
- 它本身不能編碼 reverse transcriptase，因此屬於 non-autonomous retrotransposon
- **它會利用 L1 提供的轉座機制，進行 retrotransposition**
- 圖中 Alu 在約 40 Mya 附近出現明顯高峰，表示這個家族在該時期曾經有非常活躍的擴增。

> [!Important]
> #### 必記 !!!
> - [ ]  **the modified viruses that evolved the ability to reproduce without leaving the cell !!** 😗😗

![image alt](https://raw.githubusercontent.com/Jacklyn301/3_image_bank/main/TEs_are_parasites_that_work_at_the_molecular_level_1210.png)


























