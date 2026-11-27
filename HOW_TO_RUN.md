## How to Run FilmPulse Using Google Colab

The application can be executed directly using Google Colab without installing Python or configuring a local development environment.

### Step 1: Upload the Python File

1. Open [Google Colab](https://colab.research.google.com/).
2. Create a new notebook.
3. Open the Files panel on the left.
4. Upload `filmpulse.py` into the Colab environment.

### Step 2: Install Required Libraries

Run this code in the first code cell:

```python
!pip install -q streamlit pandas numpy plotly scikit-learn joblib
```

### Step 3: Run the Streamlit Application

Run this code in the second code cell:

```python
!streamlit run filmpulse.py --server.port 8501 --server.address 0.0.0.0 --server.enableCORS false --server.enableXsrfProtection false --server.enableWebsocketCompression false > /content/streamlit.log 2>&1 &
```

### Step 4: Display the Dashboard

Run this code in the third code cell:

```python
from google.colab import output
output.serve_kernel_port_as_iframe(8501, height=900)
```

The FilmPulse dashboard will appear inside the Colab notebook.
