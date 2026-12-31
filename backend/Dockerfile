FROM python:3.12-slim

WORKDIR /app
ENV HF_HOME=/opt/hf

COPY requirements.txt resumatch/embed.py resumatch/text.py /tmp/bake/encoder/
# The sentence encoder is baked into the image so the service starts offline.
RUN pip install --no-cache-dir -r /tmp/bake/encoder/requirements.txt \
    && PYTHONPATH=/tmp/bake python -c "from encoder.embed import OnnxEmbedder; OnnxEmbedder().encode(['warm up'])" \
    && rm -rf /tmp/bake

COPY . .

RUN useradd --create-home --uid 10001 app && chown -R app /app /opt/hf
USER app

EXPOSE 8000
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
