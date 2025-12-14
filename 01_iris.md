iris 실습

no1. 

<img width="386" height="1054" alt="image" src="https://github.com/user-attachments/assets/b2af8475-4cee-4b90-9df9-81960b6edbbd" />


no2.

<img width="744" height="745" alt="image" src="https://github.com/user-attachments/assets/2dd654b4-05ff-49b1-a2cb-b15e1bb5d2e7" />



curl -X POST http://127.0.0.1:5000/iris/predict \
-H "Content-Type: application/json" \
-d '{
  "sepal_length": 5.1,
  "sepal_width": 3.5,
  "petal_length": 1.4,
  "petal_width": 0.2
}'

