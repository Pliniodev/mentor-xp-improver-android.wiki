⚠️ Explicando como adicionar o modulo sem usar o recurso do AS, pq? o android studio acaba adicionando muitos arquivos e pastas desnecesárias.

⚠️ Para modulos feature vc pode usar o comando `make create-module name=nomeDoModulo` 

- Botao direito no diretório que deseja adicionar o novo modulo
<img width="580" alt="image" src="https://github.com/user-attachments/assets/7767b988-e568-4d2c-bca7-91bdc0a43046" />

- adicione o nome do seu novo modulo
<img width="357" alt="image" src="https://github.com/user-attachments/assets/680f1546-61e7-4d50-87f4-f47784c44616" />

- copie o arquivo build.gradle do modulo :features:dogs
<img width="195" alt="image" src="https://github.com/user-attachments/assets/f10646ea-adf8-46d8-9866-f572ec6721bf" />

-adicione o caminho para o seu modulo no arquivo includes.gradle.kts
<img width="853" alt="image" src="https://github.com/user-attachments/assets/c9a60f4b-3112-4fd9-b392-01d46728a5af" />

- sync