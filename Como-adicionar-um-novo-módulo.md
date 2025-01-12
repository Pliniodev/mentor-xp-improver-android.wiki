⚠️ Explicando como adicionar o modulo sem usar o recurso do AS, pq? o android studio acaba adicionando muitos arquivos e pastas desnecesárias.

⚠️ Para modulos feature vc pode usar o comando `make create-module name=nomeDoModulo` 


## Adicionando o modulo sem usar o comando do make

- Botao direito no diretório que deseja adicionar o novo modulo
<img width="580" alt="image" src="https://github.com/user-attachments/assets/7767b988-e568-4d2c-bca7-91bdc0a43046" />

- adicione o nome do seu novo modulo ( sempre que aparecer escrito como "seu" vc deve colocar o nome que preferir ao arquivo citado)
<img width="357" alt="image" src="https://github.com/user-attachments/assets/680f1546-61e7-4d50-87f4-f47784c44616" />

- copie o arquivo build.gradle do modulo :features:dogs e cole no novoModulo
<img width="195" alt="image" src="https://github.com/user-attachments/assets/f10646ea-adf8-46d8-9866-f572ec6721bf" />

-adicione o caminho para o seu modulo no arquivo includes.gradle.kts
<img width="853" alt="image" src="https://github.com/user-attachments/assets/c9a60f4b-3112-4fd9-b392-01d46728a5af" />

- corrija no arquivo build.gradle.kts do seu novo modulo o namespace com o nome do seu modulo
<img width="558" alt="image" src="https://github.com/user-attachments/assets/01c51ff9-b86d-4834-8da3-358bed48ac73" />

- SYNC

## Pronto o módulo está criado agora vamos adicionar as pastas

- botao direito no seu modulo, e crie um diretório
<img width="645" alt="image" src="https://github.com/user-attachments/assets/7af1fa41-9ab3-46f1-9bd1-8cd035a40d00" />

- Adicione um src/main/kotlin
<img width="368" alt="image" src="https://github.com/user-attachments/assets/d1305c37-4bc8-47ee-bb31-7a43eae93018" />

- dentro da pasta kotlin adicione os packages dessa forma 
<img width="368" alt="image" src="https://github.com/user-attachments/assets/9ca970ee-32aa-42e5-91b6-41cd20cc080c" />

- o resultado deve ser como esse
<img width="516" alt="image" src="https://github.com/user-attachments/assets/1c4db8c2-56cc-4a30-860d-17129faf8ce4" />

Fim