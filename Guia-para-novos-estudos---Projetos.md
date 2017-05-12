No XNAT, os dados são organizados em projetos, e o acesso para os seus dados é controlado em nível de projeto. Isso facilita para coordenadores de estudos gerenciarem quem tem acesso a quais dados no seu estudo. O XNAT também proporciona a capacidade de compartilhar dados entre projetos, tornando possível o suporte a uma grande variedade de estudos complexos, como os estudos multi-site.

Dentro de um projeto, os dados são organizados baseados nos seguintes princípios:

**Projeto** é um conjunto de **sujeitos** e seus dados associados. Se algum dado de projeto não está como específico ao sujeito, ele pode ser guardado em nível de projeto.

![](https://cloud.githubusercontent.com/assets/26801013/26007735/372f03cc-3718-11e7-853f-706128266ae7.png)

**Sujeito** é o termo que o XNAT usa para ‘participante de um estudo’, seja uma pessoa, um objeto, etc. Todos dados do sujeito no XNAT devem ser não-identificados, visto que não há suporte à proteção de dados. Cada parte de um protocolo de estudo que é feita em um sujeito é referida como um **experimento**.

![](https://cloud.githubusercontent.com/assets/26801013/26007740/38a0f058-3718-11e7-87f4-8a2967ccaa44.png)

Em uma dada **visita**, o sujeito pode ser escaneado uma única vez. Ou o sujeito pode ter uma série de escaneamentos e outros exames que duram uma sessão múltipla. Ou, em um estudo longitudinal, o sujeito pode retornar repetidas vezes para o exame.

E também, a cada sessão de imagem pode ser atribuída uma série de **assessments** de qualidade, ou serem executadas através de pipelines de processamento que adicionam novos dados como **recursos** adicionais.

Um projeto no XNAT pode ser anexado à conta para todos esses casos.

