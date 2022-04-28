# Общие сведения
---
```
build-job:
  stage: build
  script:
    - echo "Hello, $GITLAB_USER_LOGIN!"
```

- `build-job`: Название джобы
- `stage`: стадия, к которой относится джоба
- `script`: Блок, в котором указано, что делать

# Дополнительные блоки:
---
- `default`: докер-контейнер, в котором будет гоняться CI
- `variables`: возможность забирать инфу из env. Есть [дефолтные переменные](https://docs.gitlab.com/ee/ci/variables/predefined_variables.html).
- `cache`: файлы, которые могут понадобиться в процессе выполнения пайплайна
- `artifacts`: файлы, которые являются результатом прохождения пайплайна и могу понадобиться человеку. Пример:

    ```
    pdf:
      script: xelatex mycv.tex
      artifacts:
        paths:
          - mycv.pdf
        expire_in: 1 week
    ```
# Прочее
- Можно зарегестрировать раннер использовать Docker как executor. [Link](https://docs.gitlab.com/ee/ci/docker/using_docker_images.html)