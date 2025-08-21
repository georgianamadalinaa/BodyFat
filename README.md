# BodyFat
Acest proiect implementează un model de rețele neuronale artificiale (ANN) pentru a estima procentul de grăsime corporală (BodyFat) pe baza unor date antropometrice. Proiectul include pașii compleți de preprocesare, analiză statistică și evaluare a performanței modelului.  
📌 Funcționalități  
📊 Analiză statistică a dataset-ului:  
Acuratețe, media, cea mai frecventă valoare (mode)  
Intervalele valorilor și deviația standard  
Matricea de corelație între variabile  
⚖️ Normalizare și împărțire a datelor în set de antrenare și test  
🧠 Model neuronal pentru predicția procentului de grăsime corporală  

✅ Evaluare performanță:  
Matrice de confuzie  
Metrici de acuratețe

⚙️ Tehnologii și librării utilizate  
Python   
NumPy  – pentru manipularea și analiza datelor  
Matplotlib / Seaborn – vizualizări statistice  
scikit-learn – normalizare, împărțire train/test, matrice de confuzie, metrici  
keras (cu backend TensorFlow) → Sequential, Dense  
Optimizatori: SGD și Adam

📌 Descriere cod – Model neuronal BodyFat  
Acest script definește, antrenează și evaluează un model neuronal secvențial utilizând Keras și date normalizate (de antrenare și test).  
![model neuronal](https://github.com/georgianamadalinaa/BodyFat/blob/main/model%20neuronal.png?raw=true)

Modelul este de tip Sequential, cu straturi fully connected (Dense) și funcții de activare mixte.  

  Compilarea modelului  
Optimizator: Adam, cu learning_rate=0.04  
Funcție de pierdere: categorical_crossentropy  
Metrică de evaluare: accuracy  

Antrenarea și testarea modelului  
Modelul este antrenat pe datele normalizate x_antr_scaled_df, y_antr_scaled_df timp de 100 de epoci.  
Se rulează apoi și pe datele de test x_test_scaled_df, y_test_scaled_df.  
La fiecare pas, se afișează acuratețea obținută. 

Predicții și evaluare  
Se generează predicții pe setul de test cu model2.predict().  
Valorile reale (y_test_class) și cele prezise (y_pred_class) sunt comparate cu:  
  Raportul de clasificare (classification_report) → acuratețe, precizie, recall, f1-score.  
  Matricea de confuzie (confusion_matrix) → distribuția corect/incorect a predicțiilor.
