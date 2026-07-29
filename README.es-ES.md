# Calendario Lunar Tradicional Chino
> Debido a necesidades laborales recientes, necesitaba implementar funciones de auspicios y tabúes (吉凶宜忌) del calendario lunar tradicional. Mientras buscaba en GitHub, encontré un proyecto muy interesante y decidí encapsularlo como una API.
> 
```bash
curl -X 'POST' \
  'http://127.0.0.1:8080/api/lunar' \
  -H 'accept: application/json' \
  -H 'Content-Type: application/json' \
  -d '{
      "year": 2024,
      "month": 4,
      "day": 23,
      "hour": 9,
      "minute": 51
  }'
```


> Para la llamada mediante Python, puede consultar el archivo test.py en el directorio.

![image.png](image.png) 

> La información es muy completa, aunque algunas partes pueden ser difíciles de comprender.
> 
> Dirección del proyecto original: [github地址](https://github.com/OPN48/cnlunar.git)
> 


## Método de uso 1: Entorno virtual de Python
> Instalar miniconda/anaconda

```bash
# Clonar el proyecto
git clone https://github.com/a-zhui/chinese_lunar_api.git

cd chinese_lunar_api # Entrar al directorio raíz del proyecto

```

```bash
# Construir el entorno virtual
conda create -n chinese_lunar_api python=3.10
conda activate chinese_lunar_api
pip install -r requirements.txt

```

```bash
# Iniciar el servicio
uvicorn --host 0.0.0.0 --port 7860 api:api
```



## Método de uso 2: Docker
```bash
# Imagen de Alibaba Cloud
docker run -it -d -p 8080:7860 --restart always --name chinese_lunar registry.cn-hangzhou.aliyuncs.com/bocai123/chinese_lunar:1.0 
```
