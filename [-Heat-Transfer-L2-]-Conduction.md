
# Fourier Law

Q = -k A (dT / dx) , in x-axis for example
Q = -k A (dT / dx) , Q = -k A (dT / dy) , Q = -k A (dT / dz)

經由上述式子，可以得知，熱傳方向，和溫度梯度方向平行，垂直於等溫線


# Heat Diffusion Equation (Energy Equation)

aka Heat Equation.

一般狀況 (密度，比熱固定)，如果物體內部靜止 ，溫度分佈維時間的函數以能量觀點可以推倒下列式子，應用於不同座標

## 直角座標 T(x,y,z,t)

推導過程 : 能量守恒(Qin - Wout = Eg) => 泰勒級數展開 => 將Fourier Law 代入 => 得 x,y,z 方向的熱傳率，加上能量產生率 => 整合成...

## 圓柱座標 T(r,theta,z)

推導過程 : Similar procedure

## 球座標 T(r,theta,phi)

推導過程 : Similar procedure

## Sumup

* 若穩態，則代表，不隨時間而改變，對時間的微分為零
* 若少哪一個維度，則去除哪一個維度的項
* 若沒有熱源產生則 g_dot = 0

# Thermal Conductivity

* 熱傳導係數 => 是透過實驗的方法去得到的
* 熱傳導係數單位為 => W/moC
* k 的大小取決於材料導熱的性質， => 由於材料本身的各處分子結構的排列差異，與溫度影響分子活動的效應 (熱傳導係數，會隨物體內部的 位置，溫度，而改變)
* 若材料有等向性 (isentropic) 則 k 在任意方向皆相同
* 若材料有均質性 (homogeneous) 則 k 在任異處皆相同

## vapor's thermal conductivity

* 氣體是藉由分子碰撞來傳地能量
* 溫度高代表分子動能高 => 代表較大的碰撞次數 => 較佳熱傳導性
* 溫度越高，氣體的熱傳導係數越大
* 分子量越大，熱傳導係數越小
* 壓力增大(溫度不變)，單位體積內的分子數增加，但分子動能沒變，傳導性不變　

## liquid's thermal conductivity

* 液體是藉由分子碰撞來傳地能量，不過液體間的間距較小 => 故分子之間的作用力，也會影響
* 大部分的液體，其熱傳導係數，會隨著溫度增加而降低 (但是水跟甘油有一定的區間，不受用)
* 壓力沒影響

## solid's thermal conductivity

* 分子之間具有固定鍵結 => 是用 晶格的震動(非金屬 Major) + 自由電子(金屬 Major)傳遞 ，兩種方式來傳地能量
* 好的電導體，也是好的熱導體
* 壓力沒影響 

## SumUp => 固體 > 液體 >氣體

* 固體 (10^2)
* 液體 (10^-1)
* 氣體 (10^-2)

# Boundary Conditions

## Dimensions

* 物體內的溫度 ，隨著 時間 與 空間 而改變的 T(x,y,z,t)
* 一般來說，溫度變化不大，材料是 homogeneous 時可以把 k = const (如此 non-linear -> linear)
* thermal diffusivity (傳導能力 / 儲熱能力(材料熱容量)) 
* possion equation
* Laplace equation

##  4 BCs

* [BC1] Const Temperature
* [BC2] Const Heat Flux
* [BC3] No Heat Flux (adiabatic)
* [BC4] Convection