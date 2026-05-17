# Time-Based Market Basket & Supply Chain Analytics

## 📌 Layihə Haqqında (Overview)
Bu layihə, pərakəndə satış (retail) və anbar idarəçiliyi dataları üzərində qurulmuş genişhəcmli analitik hesabatdır. Layihənin əsas məqsədi müştərilərin alış davranışlarını (hansı məhsulların birlikdə, hansı zaman intervallarında alındığını) aşkar etmək və eyni zamanda anbarlardakı tələb-təchizat balansını optimallaşdırmaqdır.

Layihə 3 əsas analitik modulu əhatə edir:
1. **Zaman Formatlı Satış Səbəti Analizi (Market Basket Analysis):** Müştərilərin alış trendlərinin saatlar və günlər üzrə analizi.
2. **Məhsul Analizi (Product Insights):** Məhsul kateqoriyalarının rentabelliyi və satış sürəti.
3. **Tələb və Təchizat Analizi (Demand & Supply):** Anbarlar üzrə qalıqların və logistik effektivliyin izlənilməsi.

---

## 📐 Data Modeli (Data Modeling)
Hesabatın arxasında professional relyasion data modeli (Star/Snowflake Schema) dayanır. Model aşağıdakı cədvəllər arasında qurulmuşdur:
- `Transactions` & `Transaction_Products` (Fakt cədvəlləri - Satış və Səbət detalları)
- `Products` (Dim cədvəli - Məhsul məlumatları və kateqoriyaları)
- `Warehouses` (Dim cədvəli - Anbar yerləşmələri və logistik qovşaqlar)

---

## 📊 Hesabatın Səhifələri və Funksionallıqları

### 1. Zaman Formatlı Satış Səbəti Analizi
- **Birlikdə Alınan Məhsullar (Cross-Selling):** Müştərilərin ən çox hansı məhsulları bir yerdə aldığının təyini (Kross-satış strategiyaları üçün).
- **Zaman Dinamikası:** Satışların günün saatlarına (səhər, günorta, axşam) və həftənin günlərinə görə intensivliyi.

📸 *Dashboard-dan ekran görüntüsünü bura əlavə edin:*
![Market Basket Analysis](market_basket_dashboard.png)

### 2. Tələb və Təchizat Analizi
- **Anbar Effektivliyi:** Hansı anbarın daha aktiv işlədiyinin və məhsul dövriyyəsinin sürətinin analizi.
- **Tələb Proqnozu üçün Hazırlıq:** Satış sürətinə əsasən kritik stok səviyyələrinin izlənilməsi.

📸 *Dashboard-dan ekran görüntüsünü bura əlavə edin:*
![Supply Chain Analysis](supply_chain_dashboard.png)

---

## 🛠️ Texniki Alətlər (Technical Stack)
- **Power BI Desktop:** İnteraktiv vizuallaşdırma və hesabatlıq.
- **Power Query:** Çoxsaylı cədvəllərin (Transactions, Products, Warehouses) təmizlənməsi və relyasion modelə hazırlanması (ETL).
- **DAX (Data Analysis Expressions):**
  - Eyni səbətdə (Transaction ID) fərqli məhsulların kəsişməsini tapan mürəkkəb DAX alqoritmləri.
  - Zaman əsaslı (Time-intelligence) və anbar qalıqlarını hesablayan dinamik metrikalar.

## 🚀 Layihəni Necə İstifadə Etməli? (How to Run)
1. Bu repository-ni klonlayın və ya ZIP formatında endirin.
2. Qovluqdakı `.pbix` uzantılı Power BI faylını açaraq hesabatı tam interaktiv (filtrlər və cross-filtering funksiyaları ilə) şəkildə araşdırın.
