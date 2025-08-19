# Twitter Sentiment Analysis

Bu proje, Twitter verilerini kullanarak tweetlerin **duygu analizini** yapmayı amaçlamaktadır. Projede temel olarak **negatif (-1), nötr (0) ve pozitif (1)** kategorilerinde sınıflandırma yapılmıştır.

---

## Veri Seti

- **Kaynak:** https://www.kaggle.com/datasets/saurabhshahane/twitter-sentiment-dataset 
- **Özellikler:**  
  - `clean_text`: Temizlenmiş tweet metni  
  - `category`: Duygu etiketi (-1, 0, 1)  

- **Veri Temizliği:**  
  - Eksik değerler kaldırıldı  
  - Küçük harf, özel karakter ve URL temizliği uygulandı  

---

## Kullanılan Araçlar

- Python 3  
- Pandas, Numpy  
- Scikit-learn (TfidfVectorizer, LogisticRegression)  
- Matplotlib, Seaborn  

---

## Analiz ve Modelleme

1. Tweetlerin duygu dağılımı görselleştirildi.  
2. Veri eğitim ve test setine ayrıldı (80-20).  
3. TF-IDF ile metinler sayısal forma dönüştürüldü.  
4. Logistic Regression ile sınıflandırma yapıldı.  
5. Model doğruluğu: **~92.5%**  
6. Karışıklık matrisi ile sınıf bazlı performans değerlendirildi.  

---

## Örnek Tahminler

```python
tweets = [
    "I love this product!",
    "I hate waiting in long lines.",
    "The movie was okay, nothing special."
]

tweets_vec = vectorizer.transform(tweets)
predictions = model.predict(tweets_vec)
print(predictions)
