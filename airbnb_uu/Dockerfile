FROM python:3.11-slim

# System dependencies required by geopandas, opencv, shapely
RUN apt-get update && apt-get install -y --no-install-recommends \
    libgdal-dev \
    gdal-bin \
    libgeos-dev \
    libproj-dev \
    libgl1 \
    libglib2.0-0 \
    gcc \
    g++ \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

# Install Python dependencies first (layer is cached unless requirements change)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Pre-download NLTK vader lexicon
RUN python -c "import nltk; nltk.download('vader_lexicon', quiet=True)"

# Copy notebooks
COPY clean_airbnb.ipynb .
COPY scrape.ipynb .

# Copy all data (this layer will be large — ~5-10 GB)
COPY data/ ./data/

EXPOSE 8888

CMD ["jupyter", "notebook", \
     "--ip=0.0.0.0", \
     "--port=8888", \
     "--no-browser", \
     "--allow-root", \
     "--NotebookApp.token=''", \
     "--NotebookApp.password=''"]
