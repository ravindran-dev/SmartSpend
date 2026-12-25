#  Smart Expense Tracker with ML-Powered Bill Extraction  

##  Project Overview  
This project is an **intelligent expense tracking system** that revolutionizes financial management through **Machine Learning and OCR technology**. Users can simply upload bill/receipt images, and the system automatically extracts all relevant information including amounts, vendors, dates, and line items, then intelligently categorizes expenses using a trained ML model.

The system provides a **comprehensive dashboard with insights, charts, and analytics** to help individuals and businesses make data-driven financial decisions.

##  Key Features  

### **ML-Powered Bill Extraction**
- **Advanced OCR Processing** – Extract text from any bill/receipt format
- **Smart Data Extraction** – Automatically identify amounts, vendors, dates, items
- **Intelligent Categorization** – ML model categorizes expenses with high accuracy
- **Multi-format Support** – Works with PNG, JPEG, TIFF, and other image formats

### **Intelligent Analytics**
- **Interactive Dashboard** – Real-time spending visualizations
- **Predictive Insights** – ML-driven spending pattern analysis  
- **Budget Tracking** – Smart alerts and recommendations
- **Custom Reports** – Export detailed reports in PDF/CSV formats

###  **Advanced Technology**
- **Real-time Processing** – Instant bill analysis and categorization
- **High Accuracy OCR** – Optimized image preprocessing for better text extraction
- **Scalable Architecture** – Handles multiple bill uploads efficiently
- **Error Handling** – Robust validation and fallback mechanisms



##  Tech Stack  

### **Frontend**
- React.js 18 with modern hooks
- Tailwind CSS for responsive design
- Framer Motion for smooth animations  
- Lucide React for beautiful icons
- Vite for fast development

### **Backend & ML**
- Flask with CORS support
- OpenCV for image preprocessing
- Tesseract OCR for text extraction
- scikit-learn for ML categorization
- NumPy & Pandas for data processing

### **Machine Learning Pipeline**
- **Text Processing**: TF-IDF vectorization for bill descriptions
- **Feature Engineering**: Amount, date, vendor analysis
- **Classification**: Logistic Regression with hybrid features
- **Model Persistence**: Joblib for model serialization



##  Project Structure  
```yaml
SmartSpend/
├── frontend/                 # React application
│   ├── src/
│   │   ├── components/      # UI components
│   │   │   ├── Dashboard.jsx
│   │   │   ├── UploadCard.jsx  # ML bill upload
│   │   │   ├── ExpenseTable.jsx
│   │   │   └── ...
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── package.json
│   └── vite.config.js
│
├── backend/                  # Flask API server
│   ├── app.py               # Main ML API application
│   ├── test_extraction.py   # Testing utilities
│   └── requirements.txt     # Python dependencies
│
├── Expense_model/           # ML model training
│   ├── Expense_Categorization_Model.ipynb
│   ├── expense_model.pkl    # Trained ML model
│   └── exp.csv             # Training dataset
│
├── ML_SETUP.md             # Detailed setup guide
├── setup.bat               # Windows setup script
└── requirements.txt        # Project dependencies
```


##  Quick Setup  

###  **Automated Setup (Windows)**
```bash
# Run the setup script
setup.bat
```

###  **Manual Setup**

#### 1️ **Install Tesseract OCR**
- **Windows**: Download from [Tesseract GitHub](https://github.com/UB-Mannheim/tesseract/wiki)
- **macOS**: `brew install tesseract`
- **Linux**: `sudo apt-get install tesseract-ocr`

#### 2️ **Backend Setup**
```bash
cd backend
pip install -r requirements.txt
python app.py  # Starts on http://localhost:5000
```

#### 3️ **Frontend Setup**
```bash
cd frontend
npm install
npm start  # Starts on http://localhost:5173
```

#### 4️ **Test the System**
```bash
cd backend
python test_extraction.py
```

##  **How It Works**

### 1. **Upload Bill Image**
- Drag & drop or click to upload bill/receipt
- Supports all common image formats
- Real-time upload progress

### 2. **ML Processing Pipeline**
```
Image → OCR Preprocessing → Text Extraction → 
Data Parsing → ML Categorization → Results Display
```

### 3. **Intelligent Extraction**
- **Vendor Detection**: Identifies merchant/store name
- **Amount Recognition**: Finds total and line item amounts
- **Date Extraction**: Parses transaction dates
- **Item Analysis**: Lists individual purchased items
- **Smart Categorization**: ML model assigns expense category

### 4. **Review & Save**
- Review extracted information
- Make manual corrections if needed
- Add to expense database with one click



##  **ML Model Details**

### **Training Features**
- **Text Features**: TF-IDF vectors from bill descriptions
- **Numeric Features**: Amount, day of week, month
- **Hybrid Pipeline**: Combines text and numeric processing

### **Model Performance**
- **Algorithm**: Logistic Regression with regularization
- **Feature Processing**: StandardScaler + TfidfVectorizer
- **Validation**: Cross-validation with 80/20 split
- **Categories**: Food, Transportation, Utilities, Shopping, etc.

### **Continuous Learning**
- Model can be retrained with new data
- User corrections improve future predictions
- Regular model updates for better accuracy



##  **API Documentation**

### **Endpoints**
- `POST /api/process-bill` - Upload and process bill images
- `POST /api/categorize-expense` - Categorize individual expenses  
- `GET /api/health` - System health check

### **Example Response**
```json
{
  "success": true,
  "vendor": "Walmart Supercenter",
  "total_amount": 45.67,
  "dates": ["2025-10-01"],
  "category": "Groceries",
  "items": ["Milk", "Bread", "Eggs"],
  "confidence": 0.89
}
```



##  **Advanced Features**

### **Image Preprocessing**
- Gaussian blur for noise reduction
- OTSU thresholding for optimal binarization
- Morphological operations for text clarity

### **Error Handling**
- Fallback mechanisms for poor image quality
- Manual correction interface
- Confidence scoring for predictions

### **Performance Optimization**
- Async processing for large images
- Caching for repeated requests
- Batch processing capabilities

---

##  **Contributing**

1. Fork the repository
2. Create feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---



##  Installation & Setup  

### 1️ Clone the Repository  
```bash
git clone https://github.com/your-username/expense-tracker-ocr-ml.git
cd expense-tracker-ocr-ml
```
### 2️ Backend Setup
```bash

cd backend
python -m venv venv
source venv/bin/activate   # (Linux/Mac)
venv\Scripts\activate      # (Windows)
pip install -r requirements.txt
python app.py
```
Backend will start at  http://localhost:5000/

### 3️ Frontend Setup
```bash

cd frontend
npm install
npm start
```
Frontend will start at  http://localhost:3000/



##  Contribution Guidelines
- Fork this repo 

- Create a new branch (feature-new) 

- Commit changes (git commit -m "Add new feature") 
- Push to branch (git push origin feature-new) 

- Create a Pull Request 

##  License
This project is licensed under the MIT License – free to use and modify.

##  Team / Contributors
- Thulasiram K – Frontend & UI (Team Lead)
- Ravindran S – ML & Backend

<!-- about-the-author:start -->

<br />

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=120&section=header&text=About%20the%20Author&fontSize=30&fontColor=ffffff&fontAlignY=65&animation=fadeIn" width="100%" alt="About the Author" />

<a href="https://github.com/ravindran-dev">
  <img src="https://avatars.githubusercontent.com/ravindran-dev?size=220" width="110" alt="Ravindran S" />
</a>

<h3>Ravindran S</h3>

<a href="https://github.com/ravindran-dev">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=16&duration=2800&pause=900&color=7F3FF2&center=true&vCenter=true&width=520&height=32&lines=AI+%26+ML+Engineer;Linux+%26+Systems+Builder;Full-Stack+Developer;Edge+AI+%C2%B7+Wayland+%C2%B7+Rust" alt="AI & ML Engineer · Linux & Systems Builder · Full-Stack Developer" />
</a>

<p>
  <img src="https://img.shields.io/badge/B.E.%20CSE%20(AI%20%26%20ML)-Chennai%20Institute%20of%20Technology-7F3FF2?style=flat-square" alt="B.E. CSE (AI & ML), Chennai Institute of Technology" />
  <img src="https://img.shields.io/badge/Based%20in-Chennai%2C%20India-1f2937?style=flat-square" alt="Chennai, India" />
</p>

<sub>I build keyboard-first Linux desktops, small and fast edge-AI models, and full-stack products that run where people need them.</sub>

<br /><br />

<table>
  <tr>
    <td align="center" width="25%"><img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Animals/Penguin.png" width="36" alt="" /><br /><b>Linux &amp; Systems</b><br /><sub>Wayland desktops, Arch tooling, kernel-level security</sub></td>
    <td align="center" width="25%"><img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Hand%20gestures/Brain.png" width="36" alt="" /><br /><b>Edge AI &amp; ML</b><br /><sub>Sub-1 GFLOP vision models, local LLM agents</sub></td>
    <td align="center" width="25%"><img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Laptop.png" width="36" alt="" /><br /><b>Full-Stack</b><br /><sub>FastAPI, TypeScript and Next.js, native Kotlin</sub></td>
    <td align="center" width="25%"><img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Keyboard.png" width="36" alt="" /><br /><b>R NVIM</b><br /><sub>A fast, keyboard-first Neovim setup</sub></td>
  </tr>
</table>

<br />

<img src="https://skillicons.dev/icons?i=py,cpp,rust,go,ts,react,fastapi,pytorch,linux,arch,docker,aws&theme=dark" alt="Python, C++, Rust, Go, TypeScript, React, FastAPI, PyTorch, Linux, Arch, Docker, AWS" />

<br /><br />

<a href="https://ravindran-dev.github.io"><img src="https://img.shields.io/badge/Portfolio-ravindran--dev.github.io-7F3FF2?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
<a href="https://github.com/ravindran-dev"><img src="https://img.shields.io/badge/GitHub-ravindran--dev-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
<a href="https://www.linkedin.com/in/ravindran-s-982702327"><img src="https://img.shields.io/badge/LinkedIn-Ravindran%20S-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<br />
<a href="https://leetcode.com/u/ravindrans_dev/"><img src="https://img.shields.io/badge/LeetCode-ravindrans__dev-FFA116?style=for-the-badge&logo=leetcode&logoColor=111111" alt="LeetCode" /></a>
<a href="https://stackoverflow.com/users/32134462/ravindran-s"><img src="https://img.shields.io/badge/Stack%20Overflow-Ravindran%20S-F58025?style=for-the-badge&logo=stackoverflow&logoColor=white" alt="Stack Overflow" /></a>
<a href="mailto:ravindrans.dev@gmail.com"><img src="https://img.shields.io/badge/Email-ravindrans.dev%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>

<br /><br />

<a href="https://github.com/ravindran-dev"><img src="https://img.shields.io/github/followers/ravindran-dev?label=Follow%20%40ravindran-dev&style=social" alt="Follow @ravindran-dev" /></a>

<sub>If this project helped you, a star on the repo means a lot.</sub>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=90&section=footer" width="100%" alt="" />

</div>

<!-- about-the-author:end -->
