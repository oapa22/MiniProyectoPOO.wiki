### Diagrama de clase
<div>
<p style = 'text-align:center;'>
<img src="https://www.plantuml.com/plantuml/png/NO-nJiGm38PtFuN7EpMLc6ywHYGsn1o5O4uMIK2nWrGGxuuR22ri_lpRdvEpQAZQSW9vvl8QQiWOKn2vLgtyq9HkuakvutV2A-W1thBju0VC9MGweMY5ELoiug8m2sKIfVg3CLGow5DJA_n6LLYNqyemUS-5rVk3K7fok0eTcilXq3ZyDXnXMjC-kDLZoJgsDS9HTfNnS8ty3s-dBEctnjoUTi-uaDx__kCGatJZlvx3rfb5boDymfdAOylf2m00" width="400px">
</p>
</div>

$$I = \int_{3}^{5}(-x^2 + 8x -12)dx $$

$$I = \int_{0}^{2}3x^2dx $$

$$I = \int_{-1}^{1}(x + 2x^2 - x^3 + 5x^4)dx $$

$$I = \int_{1}^{2}\frac{2x + 1}{x^2+x}dx $$

$$I = \int_{0}^{1}e^xdx $$

$$I = \int_{2}^{3}\frac{1}{\sqrt{x-1}}dx $$

$$I = \int_{0}^{1}\frac{1}{1 + x^2}dx $$

| **f(x)**                                        | **Simpson 1/3**           | **Simpson Compuesta**     | **Simpson Extendida** | **Valor esperado** |
|-------------------------------------------------|---------------------------|---------------------------|-----------------------|--------------------|
| $$I = \int_{3}^{5}(-x^2 + 8x -12)dx $$          | **0.0033333333333329662** | **0.0033333333333338544** |                       |           **7,33** |
| $$I = \int_{0}^{2}3x^2dx $$                     | **0.0**                   | **0.0**                   |                       |              **8** |
| $$I = \int_{-1}^{1}(x + 2x^2 - x^3 + 5x^4)dx $$ | **1.3336666666666668**    | **0.002466666666667283**  |                       |          **3,333** |
| $$I = \int_{1}^{2}\frac{2x + 1}{x^2+x}dx $$     | **0.0013899999999997803** | **5.504859851512833E-6**  |                       |        **1,09861** |
| $$I = \int_{0}^{1}e^xdx $$                      | **5.811518765928003E-4**  | **2.7819248233917904E-6** |                       |        **1,71828** |
| $$I = \int_{2}^{3}\frac{1}{\sqrt{x-1}}dx $$     | **4.2185081624213083E-4** | **1.0559276367727577E-6** |                       |       **0,828427** |
| $$I = \int_{0}^{1}\frac{1}{1 + x^2}dx $$        | **0.0020646666666667146** | **1.534848037554326E-7**  |                       |       **0,785398** |