                                                      TUTORIAL ESP-8266



                    O microcontrolador esp-8266 , não é tão conhecido no mercado, sendo usado o meu processador,                     
                    e sim é usado com ,simples módulo wi-Fi, para o microcontrolador Arduíno.
                    Mas o esp-8266, é um microcontrolador muito mais potente em questão de processamento                              
                    e com um módulo Wi-Fi integrado, sendo assim tem um custo benefício muito melhor.

                 
                     Quem gostaria de saber mais sobre processamento,custo beneficio e tudo sobre o ESP-8266.
                     
                                         
                                          acesse o link abaixo:Para sabe sobre o ESP-8266
  
                                      [link]( https://www.embarcados.com.br/modulo-esp8266/)

                                        ESP-8266 : pode ser usado para internet das coisas.
       
                   
                                              
                                                   Internet das coisas No mundo 
 
                   Hoje em dia a internet das coisas é muito mais que uma ideia, é uma realidade que está                
                   aparecendo aos poucos no dia-a-dia, com lavadoras de roupas que podem ser controladas             
                   pela internet via wi-fi de um aplicativo pelo celular, de um aplicativo que controla                    
                   quanto sares-condicionados tiver, podendo controlar individualmente cada um deles,               
                   televisões que acessam a internet via wi-fi.


                  Smart TV – Uma televisão que se conecta a internet via wi-fi, sem depender de nenhum        
                  equipamento terceiro, com aplicativos como Google, Netflix, youtube entre outras.


                  Lavadora e Secadora de roupas (LWS 15 Electrolux) - Uma lavadora que pode ser programada,           
                  para lavar e secar sem alguém chegar perto, somente usando o celular e um aplicativo,
                  tudo via wi-fi.


                                      
                                    acesse o link abaixo:Para sabe sobre internet das coisas.


                                       [link]( https://pt.wikipedia.org/wiki/Internet_das_coisas)
                                      

                                                      Thingspeak  


                De acordo com seus desenvolvedores, "ThingSpeak é um aplicativo e API de Internet de 
                coisas (IoT) de código aberto para armazenar e recuperar dados de coisas usando o protocolo
                HTTP pela Internet ou através de uma Rede de Área Local. O ThingSpeak permite a criação de 
                aplicativos de registro de sensores, aplicativos de localização de rastreamento e uma rede 
                social de coisas com atualizações de status.
                Podendo ser usado com o ESP-8266 para diversos projetos de usando a internet como aliada.


                                 acesse o link abaixo:Para sabe sobre Thingspeak  

                                             [link](https://thingspeak.com/)


                                
                                   Instalação do ambiente de desenvolvimento 
	

                 1°passo.
                                              Baixar software: ARDUÍNO.
        
                                           link para como fazer o download:

                 https://github.com/cristian-a-camargo/tutorial-esp8266-INICIANTE/blob/master/insta..png
              

                                          link aonde fazer o   download:

            
                                     https://www.arduino.cc/en/main/software
                 
                    
                         link aonde fazer os ajustes para usar o ambiente de desenvolvimento:

                      https://github.com/cristian-a-camargo/tutorial-esp8266-INICIANTE/blob/master/forma.png


                2°passo.


                Na tela seguinte, digite o link abaixo no campo URLs adicionais de Gerenciadores de Placas:
         
                   http://arduino.esp8266.com/stable/package_esp8266com_index.json


                              
              link aonde fazer os ajustes para usar o ambiente de desenvolvimento:

           
                   https://github.com/cristian-a-camargo/tutorial-esp8266-INICIANTE/blob/master/refe.png

              3° passo .
         
                      Agora clique em Ferramentas -> Placa -> Gerenciador de Placas:

                     link aonde fazer os ajustes para usar o ambiente de desenvolvimento 

                   https://github.com/cristian-a-camargo/tutorial-esp8266-INICIANTE/blob/master/4.png


                                     
           
                 Depois de baixado e instalado, e todos os ajustes feito para que possa ser                   
                 desenvolvidos projetos no esp-8266.
                 Começaremos com pequenos projetos com um grau de dificuldade pequeno para que                        
                 possa ir aumentando o grau de dificuldade conforme vai avançando os projetos feitos.


                O primeiro projeto desenvolvido será um projeto simples , fazer um led ligar pelo esp-8266 .

                   código do programa: ligar LED.

                                        Programa no esp-8266.(ligar led):
  
               [liga LED código](https://github.com/cristian-a-camargo/tutorial-esp8266-INICIANTE/blob/master/Ledligado.ino/Ledligado.ino.ino)


               No segundo projetos desenvolvidos, vai ser feito um acrescentamento no primeiro código,                  
               para que invés de ligar 1 LED , ligar 2  leds.
               Assim mostrando que um projeto de ter como base um  outro projeto com algumas modificações.


                 código do programa: ligar 2 LED.
             
                                                 
                                       2° programa no esp-8266.(ligar 2  LED)

            https://github.com/cristian-a-camargo/tutorial-esp8266-INICIANTE/blob/master/Ledligado2.ino/Ledligado2.ino.ino


               O grau de complexidade dos projetos vai aumentando, nesse projeto  os comandos para que   
               um LED pisque com um tempos determinado, podendo ser escolhido ao desenvolvimento do projeto , 
              nesse caso será de 2 segundos.


                                       3°   programa no esp-8266 ( fazer 1 LED piscar ):

             https://github.com/cristian-a-camargo/tutorial-esp8266-INICIANTE/blob/master/pista.led/pista.led.ino

             
              Usando novamente a lógica de fazer um programa mais complexos, acrescentando comando em um 
              programa mais simples, agora o projeto agora vai fazer 2 leds piscar.      	
                                           

                               4°programa no esp-8266( fazer  2 leds piscar ):
             
               https://github.com/cristian-a-camargo/tutorial-esp8266-INICIANTE/blob/master/pista2led/pista2led.ino

             Agora o projeto devolvido, é com outro tipo de função que o microcontrolador pode fazer. 
             Uma função de comunicação entre o microcontrolador e um usuário.

                             5°programa no ESP-8266 (comunicação com usuário );

              https://github.com/cristian-a-camargo/tutorial-esp8266-INICIANTE/blob/master/lendo.serial/lendo.serial.ino

          
            O programa desenvolvido no projeto a seguir é um projeto que une os dois tipos de projetos 
            desenvolvidos anteriormente.
            Onde terá uma interação do usuário com o microcontrolador podendo ligar e desligar um led 
            usando a tela serial apenas  digitando 1 ou 2 no teclado  .
            Esse projeto tem um grau de dificuldade maior , mas não é muito difícil de ser fazer contando                
           que tenha entendo os outros os outros  anteriores.


                              
                            6°programa no esp-8266 (usuário pode ligar e desligar o led   );


                https://github.com/cristian-a-camargo/tutorial-esp8266-INICIANTE/blob/master/acender.led.serial/acender.led.serial.ino





