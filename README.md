# TRỰC QUAN HÓA DỮ LIỆU (DATA VISUALIZATION)

## 📊 Giới thiệu môn học

Trực quan hóa dữ liệu là khoa học và nghệ thuật chuyển đổi dữ liệu thành các biểu đồ, đồ họa trực quan để con người có thể dễ dàng hiểu, phân tích và đưa ra quyết định. Môn học này kết hợp giữa khoa học máy tính, thống kê, thiết kế đồ họa và tâm lý nhận thức.

## 🎯 Mục tiêu môn học

- Hiểu các nguyên lý cơ bản của trực quan hóa dữ liệu
- Nắm vững các loại biểu đồ và khi nào sử dụng
- Thực hành với các công cụ trực quan hóa phổ biến
- Phát triển kỹ năng phân tích và truyền đạt dữ liệu hiệu quả
- Áp dụng vào các dự án thực tế

## 📚 Nội dung chương trình

### 1. Cơ sở lý thuyết
- **Tại sao cần trực quan hóa dữ liệu?**
  - Não bộ xử lý hình ảnh nhanh hơn văn bản
  - Phát hiện patterns và xu hướng dễ dàng
  - Truyền đạt thông tin hiệu quả hơn

- **Nguyên lý thiết kế trực quan**
  - Gestalt principles
  - Màu sắc và ý nghĩa
  - Typography và layout
  - Tỷ lệ data-ink ratio
  - Chartjunk và cách tránh

### 2. Các loại biểu đồ cơ bản

#### 📈 Biểu đồ so sánh
- **Bar Chart (Cột)**: So sánh giá trị giữa các nhóm
- **Column Chart (Thanh)**: Tương tự bar chart nhưng dọc
- **Grouped/Stacked Bar**: So sánh nhiều biến

#### 📉 Biểu đồ xu hướng
- **Line Chart**: Hiển thị xu hướng theo thời gian
- **Area Chart**: Tương tự line chart nhưng có vùng tô màu
- **Sparkline**: Biểu đồ mini nhúng trong văn bản

#### 🥧 Biểu đồ tỷ lệ
- **Pie Chart**: Hiển thị tỷ lệ phần trăm (nên dùng <= 5 phần)
- **Donut Chart**: Biến thể của pie chart
- **Treemap**: Hiển thị cấu trúc phân cấp

#### 📊 Biểu đồ phân bổ
- **Histogram**: Phân bổ tần suất
- **Box Plot**: Hiển thị median, quartiles, outliers
- **Violin Plot**: Kết hợp box plot và kernel density

#### 🗺️ Biểu đồ quan hệ
- **Scatter Plot**: Mối quan hệ giữa 2 biến số
- **Bubble Chart**: Scatter plot với thêm kích thước bong bóng
- **Heatmap**: Ma trận màu sắc thể hiện giá trị
- **Correlation Matrix**: Hiển thị tương quan giữa các biến

### 3. Công cụ trực quan hóa

#### Python Libraries
```python
# Matplotlib - Thư viện cơ bản nhất
import matplotlib.pyplot as plt

# Seaborn - Đẹp hơn, dễ dùng hơn
import seaborn as sns

# Plotly - Interactive charts
import plotly.express as px

# Altair - Declarative visualization
import altair as alt

# Pandas plotting
import pandas as pd
df.plot()
```

#### JavaScript Libraries
```javascript
// D3.js - Powerful và flexible nhất
// Chart.js - Đơn giản, dễ học
// Highcharts - Professional charts
// ECharts - từ Apache
```

#### BI Tools (Business Intelligence)
- **Tableau**: Công cụ drag-and-drop mạnh mẽ
- **Power BI**: Từ Microsoft, tích hợp tốt với Excel
- **Google Data Studio**: Miễn phí, dễ chia sẻ
- **Looker**: Enterprise-level analytics

### 4. Quy trình làm việc

```
1. Hiểu dữ liệu
   ├── Khám phá (EDA)
   ├── Làm sạch
   └── Biến đổi

2. Xác định mục đích
   ├── Ai là audience?
   ├── Câu hỏi nào cần trả lời?
   └── Hành động mong muốn?

3. Chọn loại biểu đồ
   ├── So sánh → Bar/Column
   ├── Xu hướng → Line
   ├── Phân bổ → Histogram
   └── Quan hệ → Scatter

4. Thiết kế
   ├── Chọn màu sắc phù hợp
   ├── Thêm labels, legends
   ├── Tối ưu hóa layout
   └── Đảm bảo accessibility

5. Review và cải thiện
   ├── Test với người dùng
   ├── Thu thập feedback
   └── Iterate
```

## 🛠️ Thực hành cơ bản

### Ví dụ 1: Line Chart với Matplotlib
```python
import matplotlib.pyplot as plt
import numpy as np

# Dữ liệu
months = ['T1', 'T2', 'T3', 'T4', 'T5', 'T6']
sales = [120, 150, 180, 160, 200, 220]

# Vẽ biểu đồ
plt.figure(figsize=(10, 6))
plt.plot(months, sales, marker='o', linewidth=2, color='#2E86AB')
plt.title('Doanh thu theo tháng', fontsize=16, fontweight='bold')
plt.xlabel('Tháng', fontsize=12)
plt.ylabel('Doanh thu (triệu VNĐ)', fontsize=12)
plt.grid(True, alpha=0.3)
plt.tight_layout()
plt.show()
```

### Ví dụ 2: Bar Chart với Seaborn
```python
import seaborn as sns
import pandas as pd

# Dữ liệu
data = pd.DataFrame({
    'Sản phẩm': ['A', 'B', 'C', 'D', 'E'],
    'Doanh số': [250, 180, 320, 210, 290]
})

# Vẽ biểu đồ
plt.figure(figsize=(10, 6))
sns.barplot(data=data, x='Sản phẩm', y='Doanh số', palette='viridis')
plt.title('Doanh số theo sản phẩm', fontsize=16)
plt.ylabel('Doanh số (đơn vị)', fontsize=12)
plt.show()
```

### Ví dụ 3: Interactive Chart với Plotly
```python
import plotly.express as px

# Dữ liệu
df = px.data.gapminder().query("year==2007")

# Tạo biểu đồ scatter interactive
fig = px.scatter(df, 
                 x="gdpPercap", 
                 y="lifeExp",
                 size="pop", 
                 color="continent",
                 hover_name="country",
                 log_x=True,
                 title="GDP vs Life Expectancy (2007)")
fig.show()
```

## 🎨 Best Practices

### ✅ Nên làm
- Chọn loại biểu đồ phù hợp với dữ liệu
- Sử dụng màu sắc có ý nghĩa và nhất quán
- Thêm title, labels rõ ràng
- Bắt đầu trục Y từ 0 (trừ khi có lý do đặc biệt)
- Sắp xếp dữ liệu logic (theo alphabet, giá trị, thời gian)
- Tối giản hóa - loại bỏ yếu tố không cần thiết
- Đảm bảo accessibility (colorblind friendly)

### ❌ Tránh
- 3D charts (khó đọc, méo dữ liệu)
- Quá nhiều màu sắc gây rối mắt
- Pie chart với quá nhiều phần (>5)
- Trục không bắt đầu từ 0 (gây hiểu lầm)
- Sử dụng sai loại biểu đồ
- Chartjunk (trang trí không cần thiết)
- Quá nhiều thông tin trong 1 biểu đồ

## 📖 Tài liệu tham khảo

### Sách hay
1. **"The Visual Display of Quantitative Information"** - Edward Tufte
2. **"Storytelling with Data"** - Cole Nussbaumer Knaflic
3. **"Information is Beautiful"** - David McCandless
4. **"The Functional Art"** - Alberto Cairo

### Trang web học tập
- [Data Visualization Catalogue](https://datavizcatalogue.com/)
- [From Data to Viz](https://www.data-to-viz.com/)
- [Flowing Data](https://flowingdata.com/)
- [Information is Beautiful](https://informationisbeautiful.net/)
- [Observable](https://observablehq.com/)

### Khóa học online
- Coursera: "Data Visualization with Python"
- DataCamp: "Data Visualization Courses"
- Udacity: "Data Visualization Nanodegree"

## 🚀 Dự án thực hành gợi ý

### Dự án cơ bản
1. **Dashboard theo dõi COVID-19**: Line charts, maps
2. **Phân tích doanh số bán hàng**: Bar charts, time series
3. **Khảo sát ý kiến**: Pie charts, bar charts

### Dự án nâng cao
1. **Interactive dashboard với Plotly Dash**
2. **Storytelling với dữ liệu môi trường**
3. **Network visualization với D3.js**
4. **Real-time data streaming dashboard**

## 💡 Tips học tập

1. **Thực hành nhiều**: Code mỗi ngày, thử nhiều loại biểu đồ
2. **Phân tích biểu đồ của người khác**: Học từ các dashboard chuyên nghiệp
3. **Tham gia cộng đồng**: Kaggle, Reddit r/dataisbeautiful
4. **Làm side projects**: Áp dụng vào dữ liệu thực tế
5. **Học thiết kế cơ bản**: Màu sắc, typography, layout

## 🔗 Resources bổ sung

- **Color palettes**: [ColorBrewer](https://colorbrewer2.org/)
- **Icons**: [Font Awesome](https://fontawesome.com/), [The Noun Project](https://thenounproject.com/)
- **Datasets**: [Kaggle](https://www.kaggle.com/), [UCI ML Repository](https://archive.ics.uci.edu/)
- **Inspiration**: [r/dataisbeautiful](https://reddit.com/r/dataisbeautiful)

## 📝 Ghi chú

Trực quan hóa dữ liệu không chỉ là vẽ biểu đồ đẹp, mà là **kể chuyện bằng dữ liệu**. Mục tiêu cuối cùng là giúp người xem hiểu insights và đưa ra quyết định tốt hơn.

---

**Bắt đầu học ngay hôm nay! 🎯**

> "The greatest value of a picture is when it forces us to notice what we never expected to see." - John Tukey
