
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

## liquid's thermal conductivity

## solid's thermal conductivity

# Boundary Conditions