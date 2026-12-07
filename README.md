# BarberFlow-Designer-UX-UI

Em uma barbearia pequena e de um único barbeiro é bem comum um fluxo grande de clientes,muitas vezes o própio barbeiro pode se perder no meio dos seus horarios pela alta demanda de clientes o que pode lhe causar prejuizos e até mesmo a perca de clientela por insatisfação. Desse modo podemos criar um sistema para agendamento de horario onde o barbeiro deixa os horarios disponiveis na semana,os serviços e valores prestados, contato com o barbeiro e a possibilidade de marcar em datas futuras( seguindo a disponibilidade dos horarios).

https://ideamap.ai/room/h9qjzlhqdpn160j

<img width="1601" height="906" alt="image" src="https://github.com/user-attachments/assets/fe178424-de19-4af9-8a5e-59fd660b571b" />
Na imagem,vemos o fluxo grama criado no Ideamap onde temos as ideias e todo o mapeamento gerado na aplicação. 

A baixo temos a arquitetura que feita no Miro, onde temos cada definição que será projetada no base44.
<img width="1913" height="917" alt="image" src="https://github.com/user-attachments/assets/fe626015-c89e-4a93-9a94-05caab985cae" />

https://miro.com/app/board/uXjVEGfxXBI=/

Aqui temos o lado do cliente.
<img width="1916" height="1039" alt="image" src="https://github.com/user-attachments/assets/07d7bc80-3b28-4a25-b0e8-e0fa2cc20671" />

Aqui temos o lado do barbeiro.
<img width="1917" height="1076" alt="image" src="https://github.com/user-attachments/assets/71b1bb91-2f9b-4715-802a-2fdc8058e79f" />

E por fim,o projeto feito no base44. 

https://app.base44.com/apps/6b155bfa05bde4d56dd461f8/editor/preview

Abaixo algumas imagens do projeto.
<img width="1920" height="866" alt="image" src="https://github.com/user-attachments/assets/6040b295-0d1f-4b77-bc00-6d2ede076a81" />

<img width="1919" height="864" alt="image" src="https://github.com/user-attachments/assets/547f8be1-2b2d-420a-a12c-be5e1993daab" />

<img width="1919" height="866" alt="image" src="https://github.com/user-attachments/assets/ddec5097-6aef-4bb7-a3e4-a9853739f8f0" />

<img width="1919" height="866" alt="image" src="https://github.com/user-attachments/assets/0286c2ca-b93c-430a-b1e2-87146c3b9966" />


Aqui consta como as Heurística de Nielsen foram aplicadas no projeto.
1. Visibilidade do estado do sistema: cada agendamento carrega um selo de status com cor própria (verde confirmado, azul concluído, vermelho cancelado), a agenda do cliente mostra esqueletos de carregamento enquanto os horários vêm do servidor, o wizard indica "Passo 2 de 3", o menu do barbeiro exibe o contador de avisos não lidos e a home mostra a disponibilidade da semana.

2. Sistema e mundo real: tudo em português, com dias da semana por extenso, "Seg — Sáb", preços em reais, duração em minutos e texto no lugar de jargão técnico.

3. Controle e liberdade: todo diálogo tem saída explícita ("Manter", "Cancelar", fechar), o cancelamento pede confirmação com motivo opcional, e o cliente pode voltar de etapa sem perder o serviço escolhido.

4. Consistência: os mesmos componentes em toda parte, botões em pílula, cabeçalho de página com etiqueta, título e descrição, e cores de status fixas (verde confirmado, azul concluído, vermelho cancelado).

5. Prevenção de erros: horário ocupado nunca aparece na lista, dia fechado aparece desabilitado, a antecedência mínima e o prazo de cancelamento são validados no servidor, e se alguém reservar o mesmo horário no meio do caminho o sistema avisa em vez de gravar duplicado. Remover serviço e cancelar agendamento pedem confirmação.

6. Reconhecer em vez de lembrar: a confirmação repete serviço, data, hora e preço, a remarcação mostra onde o horário está hoje, e o barbeiro vê cliente, telefone e observação na mesma tela.

7. Flexibilidade e eficiência: faixa de datas com rolagem, setas para pular semanas, atalho de WhatsApp para o cliente, remarcação e cancelamento sem precisar ligar.

8. Estética e minimalismo: paleta única em creme e marrom, tipografia em duas famílias, uma ação principal por tela e nenhum elemento decorativo competindo com o botão de confirmar.

9. Ajudar a reconhecer e corrigir erros: mensagens dizem o que fazer, como "Este horário acabou de ser reservado por outra pessoa. Escolha outro" e "Tentar novamente", com o limite de cancelamento informado em horas.

10. Ajuda e documentação: textos de apoio sob os controles, como "Dias fechados aparecem desabilitados" e "Deixe a pausa vazia se não houver intervalo", mais as páginas de Ajuda e Contato.

Resultado final: o cliente escolhe, confirma e remarca sem instruções externas, e o barbeiro vê o que precisa decidir sem abrir outra tela.
