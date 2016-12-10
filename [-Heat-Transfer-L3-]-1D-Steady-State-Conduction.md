
# Governing equation (統御方程式)

* Heat diffusion equation (Cartesian coordinates ， Cylindrical Coordinates ， spherical coordinate)
* Sum it up to one simple equation (n = 0 , 1 , 2) for one dimension heat diffusion equation ...
* for steady state dT/dt = 0 
* if no heat generation in the object g_dot = 0
* if Temp range is small enough and object is homogeneous ， k = const
* we can combine the eqs above with different BCs => then applying fourier law to get the heat flux !!!

# [1] Flat Surface

* BC1 => T(0)=T1 , T(L)=T2 ， T1 > T2
* BC2 => T(0)=T1 , -k(dT/dx) = q2
* BC3 => -k(dT/dx) = q1 ， -k(dT/dx) = q2 => NO SOLUTIONS
* BC4 => T(0)=T1 , -k(dT/dx) = h(T-Tinfinity) , depend on Nu(=hL/k) ， Nu is large(對流極佳)， Nu is small(物體表面絕熱)

# [2] Cylindrical Surface

# [3] if cross area is changing and k is not an constant

* 由於圓住表面，截面積不斷再改變，熱通量不為定值 (隨r而變化)
* 但能量守恒，傳入多少熱，等於傳出多少 (+ 儲存的)
* k 的不同決定溫度分佈的變化，不是線性的改變

# [4] Heat generation exist condition

# [5] Heat Resistance

* 一般假設 一維，穩態， k = const , 無熱源 ，邊界定溫

* [Case1] 平面牆問題 => Rth = dx/kA
* [Case2] 等效熱阻 => 串聯，並聯
* [Case3] 圓柱問題 => Rth = (lnro/ri)/(2*PI*k*L)
* [Case4] 對流邊界熱阻 => Rth = 1/hA
* [Case5] 接觸熱阻 => (1. 各個固體的接觸點傳導 2.空隙間氣體傳導)
* [Case6] 複合熱阻

## 流力 ~ 熱傳 ~ 電路 類比
* 速度 ~ 熱傳率 ~ 電流
* 壓降 ~ 溫度差 ~ 電位差
* 流阻 ~ 熱阻 ~ 電阻

# Insulation Boundary Thickness

* Round Tube (rcr issue)
* Spherical Tumbler
* Flat Wall

# Total heat transfer coefficient (U)

* Flat Wall
* Round Tube
* Use U to deisign HX's capability
