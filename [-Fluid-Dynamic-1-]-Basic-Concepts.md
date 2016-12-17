
# [1] Fluid and Solid

## [1-1] Fluid
* 物體受剪力下，產生連續不斷的變行，無法達到靜力平衡
* 即使剪力移除，也無法恢復到初始狀態

## [1-2] Solid
* 物體受剪力下，在彈性限度內，應力與應變呈線性關係
* 當應力解除後，則回到初使狀態

## [1-3] Difference between Fluid and Solid
* 流體分子間距離 > 固體分子間距離
* 流體 又可以分成 "氣體" ， "液體"
* 分子距離 => 氣體 > 液體 > 固體

## [1-4] 固體力學，固體受剪力作用下 (剪力與剪應變之關係)
* 剪應力(shear stress) = 剪力模數(shear modules) * 剪應變(shear strain)

## [1-5] 流體力學，流體受剪力作用下 (剪應力與剪應變率(速度梯度)之關係)
* 剪應力(shear stress) = 流體的黏滯係數 (viscosity) * 流體的流動的速度(u) / 垂直流動方向之長度 (n)

## [1-6] Newtonian Fluid , non-Newtonian Fluid , Bingham fluid , ideal fluid

### [1-6-1] Newtonian Fluid
* 流體之剪應力與剪應變率呈 "線性" 關係 
* 水，空氣，海水，油

### [1-6-2] non-Newtonian Fluid
* 流體之剪應力與剪應變率呈 "非線性" 關係 
* 血液，油漆
 * pseudoplastic -> ( m < 1 ) -> 剪應變率越大，則黏性越小(流體將會越來越稀) 
 * dilatant -> ( m > 1 ) -> 剪應變率越大，則黏性越大(流體將會越來越稠) 

### [1-6-3] Bingham Fluid
* 當剪應力小於 "臨界剪應力" 時 ， 剪應變率為零
* 當剪應力大於 "臨界剪應力" 時 ， 就是牛頓流體的性質
* 牙膏，黏土

### [1-6-4] Ideal Fluid
* 流體 "無黏性" ， "不可壓縮" 

# [2] Continuum and math descriptions

## [2-1] Continuum
* 當物質分子， mean free path << characteristic length 時 ，可以忽略各別分子之間的行為，假設物質性質 "連續分布" ，巨觀觀察

## [2-2] Knudsen Number (Kn)
* 當物質分子， mean free path > characteristic length 時 ， 個別分子行為要個別討論 "以統計力學方法"去探討
* 而 Kn ，就是用來界定 ，物質是不是連體
 * Kn > 1 => (不是連體)
 * Kn << 1 => (視為連體)

## [2-3] Fluid Particle -> Field (x,y,z,t)

## [2-4] Continuum Math Description

### [2-4-1] Lagrangian 
* 注意力集中在物質各 "質點上" ，以觀測物理性質隨時間的變化
* B = B(t)

### [2-4-2] Eulerian
* 注意力集中在 "固定在空間中的某一個範圍" ，以觀測物體隨 位置 與時間的變化
* B = B(r,t)

# [3] Fluid Viscosity

## [3-1] Viscosity Intro
* 流體在運動過程中，因流體分子與分子間的吸引力而產生碰撞 。
* 欲產生相對運動，則流體內部必產生阻力(黏滯力)

## [3-2] Shear Stress and Viscosity
* 由於阻力為流體黏滯性所產生的 ， 故阻力形成的剪應力稱為 "黏滯剪應力 (viscous shear stress)"

## [3-3] Newton's law of viscosity

## [3-4] Inviscid Fluid 
* 流體的黏滯性為零

## [3-5] Inviscid Flow
* 流體黏滯剪應力為零

## [3-6] Pressure , Temperature and Viscosity

### [3-6-1] Liquid(液體)
* 溫度升高，分子間的距離增大，分子彼此吸引力減少，黏滯性降低

### [3-6-2] Gas(氣體)
* 溫度升高，分子有很大的移動性，分子迅速產生碰撞，黏滯性更高

### [3-6-3] Pressure Influence
* 黏性受壓力影響較溫度小，故壓力可以忽略

# Fluid Compress Ratio

# Fluid Density and Surface Tension