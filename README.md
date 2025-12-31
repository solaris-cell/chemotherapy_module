# README
本モジュールは、抗がん剤投与量計算に用いられる以下の計算式をPythonで実装した研究支援用コードです。

- 体表面積（BSA）
- クレアチニンクリアランス（Cockcroft–Gault式）
- カルボプラチン投与量（Calvert式）

# 注意事項
本コードは診療行為を直接支援するものではありません。  
実際の臨床判断は必ず医師・薬剤師の判断に基づいてください。

# 関数の解説  
## BSA(h : float , w : float , form : str ) : 戻り値はfloat
### 引数  
+ h : 身長(cm), w : 体重(kg), form : 式の種類(デフォルトでは"Dubois", その他に"Fujimoto" , "Shintani")
  
### 戻値  
+ 体表面積(m^2)をfloatで返します
+ form = "Dubois"の場合 : Dubois式を使用　身長^0.725×体重^0.425×0.007184 (m^2)
+ form = "Fujimoto"の場合 : Fujimoto式を使用　身長^0.663×体重^0.444×0.008883 (m^2)
+ form = "Shintani"の場合 : Shintani式を使用　身長^0.725×体重^0.425×0.007358 (m^2)
    
## CCr_CG(age : float, w : float, cre : float , gender : str ) : 戻り値はfloat
### 引数  
+ age : 満年齢(歳) , w : 体重(kg), cre : クレアチニン(mg/dL) , gender : 性別(デフォルトでは"Male")

### 戻値  
+ クレアチニンクリアランス(Cockcroft-Gaultの式による計算) (mL/min)をfloatで返します  
+ gender = "Male"の場合 ： (140 - age) × w / (72 × cre)  
+ gender = "Female"の場合 ： 0.85 × (140 - age) × w / (72 × cre)  

## CBDCA_calvert(AUC : float , Cre : float , is_round : bool) : 戻り値はfloat  
### 引数  
+ AUC: 目標AUC(mg/mL * min) , GFR : 糸球体濾過量(ml/min)...CCr_CGで代用する
+ is_round : 丸め処理の有無。デフォルトでは True (丸め処理あり)  

### 戻値  
+ カルボプラチンを目標AUC・クレアチニンの上で投与した場合の投与量(mg)をfloatで返します。  
+ 過量投与を避けるため、デフォルトではis_round = Trueとなっています。丸め方はmath.floorに従います。  
+ 計算式 : AUC * (GFR + 25)  
+ is_round = Trueの時はmath.floor(AUC * (GFR + 25))
