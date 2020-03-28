## Como foi montado o Ambiente?

- https://support.system76.com/articles/install-tensorflow/
- https://support.system76.com/articles/use-tensorman/


## Como rodar?

```bash
$ tensorman run --gpu --python3 --jupyter bash -p 8888:8888
# Dentro do container rodar
$ jupyter notebook --ip=0.0.0.0 --no-browser
```

## Inspirações
https://www.pluralsight.com/guides/deep-learning-model-perform-binary-classification
https://machinelearningmastery.com/tensorflow-tutorial-deep-learning-with-tf-keras/
