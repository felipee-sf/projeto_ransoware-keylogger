# Projeto-Ransomware+Keylogger
#### Testes de malwares com Python em ambiente controlado.  
Esse é um projeto prático do curso de Cibersegurança da DIO disponibilizado pelo Santander.
A ideia é analisar e praticar como funcionam scripts Keylogger e Ransomwares, evidenciando assim a facilidade e eficiência de malwares.  
## Ambiente e Ferramentas
- Pasta isolada de teste
- VScode
- Python3
- Cryptography
- Pynput
- SMTPLib
- Threading
## Testes e códigos. 
### Ransomware de criptografia e descriptografia
Seguindo a documentação do repositório irei detalhar a execução dos testes.  
Começando pelo [ransomware.py](./ramsoware.py) que é o programa que criptografa, em poucos segundos, os documentos na pasta.  
São 6 funções que permitem sua funcionalidade, a função principal que é executada e mais 5 funções auxiliares: uma de geração de chave, carregamento da chave, criptografia, encontrar arquivos e de criação da mensagem de "resgate".  

<img width="1161" height="566" alt="WhatsApp Image 2026-12-20 at 4 19 55 PM" src="https://github.com/user-attachments/assets/b18e7efc-e8d5-43c0-a186-d581fe7379fd" />    
<img width="1153" height="555" alt="WhatsApp Image 2026-12-20 at 4 192 55 PM" src="https://github.com/user-attachments/assets/5ff230ef-e08a-4e75-8a92-23c71a4031f9" />

> prints dos resultados da criptografia: [dados_confi_cript.jpeg](./imagens/dados_confi_cript.jpeg) e [senhas_cript.jpeg](./imagens/senhas_cript.jpeg)

Já o programa [reverter.py](./reverter_cry.py) ele descriptografa os arquivos utilizando a chave gerada no primeiro programa, com 3 funções auxiliares e a principal, uma carrega a chave gerada anteriormente, outra usa a chave e descriptografa os arquivos criptografados que são encontrados pela terceira função de encontrar arquivos na pasta.

### KeyLogger e envios automáticos de e-mails com dados roubados  
Para o [Script de Keylogger](./script_keylogger.pyw) no python usamos a biblioteca Pynput, especificamente o comando `Keyboard`.  
Primeiro foi feita uma "ignorelist" que contém teclas que são mais usadas como auxiliares como shift, ctrl, alt e outras, para que não encha o log desnecessariamente.  
Então foi criado uma função chamada `on_press` que vai salvar e armazenar as teclas pressionadas do teclado. Feito isso, é usado o comando `keyboard.Listener` que será o responsável para aplicar a função e chamá-la sempre que uma tecla for pressionada, foi passado a função ao parâmetro *on_press=* e aplicado ao final um *.join* que manterá o script funcionando até ser fechado manualmente.  
Uma funcionalidade nativa do windows com o python, faz com que scripts *.pyw* sejam executados em segundo plano, o que acaba fazendo com que o script seja executado sem ser percebido.  

No script de [envio de email](./envio_email.py) tem a mesma ideia, mas passamos as teclas para uma variável global de log e à enviamos automáticamente via e-mail a cada 60 segundos, com a integração da biblioteca SMTPLib.
Print de e-mail automático: 

<img width="1465" height="465" alt="image" src="https://github.com/user-attachments/assets/039a8d5c-061c-443d-b5c5-1a8340a81920" />

## Dicas para mitigação  
Conforme foi demonstrado nos testes é muito simples obter dados de forma imperceptível e eficiente. Por isso precisamos estar sempre alertas com todas atividades suspeitas e links pela internet, algumas dicas que ajudam a evitar vazamentos de dados para terceiros são:
- Backups frequentes e offline
- Utilização do antivírus em tempo real
- MFA
- Privilégio mínimo
- Senhas fortes
- Atenção dobrada com phishing

## Conclusão 
Durante o desenvolvimento deste projeto ficou fácil entender o funcionamento de malwares e a lógica por trás de ameaças da internet, evidenciando a importância de constantemente aprendermos novas tecnologias e maneiras de nos proteger contra novas vulnerabilidades. Foram citado algumas dicas importantes de mitigação neste documento e é claro que são apenas algumas das várias que podemos aplicar para estarmos menos vulneráveis na internet, conforme foi dito pela profissional Isadora Ferrão, o nosso conhecimento é uma das principais defesas contra as ameaças da internet.



