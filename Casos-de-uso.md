# 📝 **Casos de Uso**

---

## 📊 **Diagrama de Casos de Uso**
![Diagrama de Casos de Uso](https://github.com/user-attachments/assets/4bb86038-3da5-49a0-b269-7491885b4e80)
---
## 📊 **Especificações de Casos de Uso**
---
<table border="1" cellpadding="10" cellspacing="0" style="border-collapse: collapse; width: 100%; text-align: left;">
  <thead>
    <tr>
      <th colspan="2" style="background-color: #f2f2f2; text-align: center; font-size: 18px;">UC001 - Adicionar Aluno</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Descrição</strong></td>
      <td>Registra dados do aluno no sistema</td>
    </tr>
    <tr>
      <td><strong>Ator(es)</strong></td>
      <td>Secretário</td>
    </tr>
    <tr>
      <td><strong>Prioridade</strong></td>
      <td>Alta</td>
    </tr>
    <tr>
      <td><strong>Risco</strong></td>
      <td>Baixo</td>
    </tr>
    <tr>
      <td><strong>Pre-condições / Suposições</strong></td>
      <td>
        1. O secretário está com o sistema iniciado na tela principal.<br>
        2. A taxa de filiação já foi paga;
      </td>
    </tr>
    <tr>
      <td><strong>Trigger</strong></td>
      <td>O Aluno ou Professor solicita ao secretário filiação de Aluno na Federação;</td>
    </tr>
    <tr>
      <td><strong>Fluxo Principal</strong></td>
      <td>
        1. O Secretário seleciona a opção “Novo Aluno” do sistema;<br>
        2. O Sistema exibe a tela de cadastro de alunos;<br>
        3. O Aluno ou Professor fornece os dados do aluno a ser cadastrado;<br>
        4. O Secretário insere os dados do Aluno no sistema;<br>
        5. O Secretário seleciona a opção “Cadastrar”;<br>
        6. O Sistema exibe que o novo aluno foi cadastrado com sucesso;<br>
      </td>
    </tr>
    <tr>
      <td><strong>Fluxo Alternativo</strong></td>
      <td>
        6.a Dados inválidos foram fornecidos<br>
        6.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos;<br>
        6.a.2 Retorna para o passo 3.<br><br>
        6.b Dados obrigatórios não foram fornecidos<br>
        6.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos;<br>
        6.b.2 Retorna para o passo 3.
      </td>
    </tr>
    <tr>
      <td><strong>Pós-condições</strong></td>
      <td>O Sistema cadastra o novo aluno.</td>
    </tr>
  </tbody>
</table>

<table>
<tr>
   <td>ID Cenário</td>
   <td></td>
   <td></td>
</tr>
<tr>
   <td>Cenário 1</td>
   <td>Fluxo Principal</td>
   <td></td>
</tr>
<tr>
   <td>Cenário 2</td>
   <td>Fluxo Principal</td>
   <td>Fluxo Alternativo 1</td>
</tr>
<tr>
   <td>Cenário 3</td>
   <td>Fluxo Principal</td>
   <td>Fluxo Alternativo 2</td>
</tr>
</table>

<table border="1" cellpadding="10" cellspacing="0" style="border-collapse: collapse; width: 100%; text-align: left;">
  <thead>
    <tr>
      <th colspan="2" style="background-color: #f2f2f2; text-align: center; font-size: 18px;">UC002 - Atualizar Aluno</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Descrição</strong></td>
      <td>Atualiza os dados pessoais de um aluno previamente cadastrado no sistema.</td>
    </tr>
    <tr>
      <td><strong>Ator(es)</strong></td>
      <td>Secretário</td>
    </tr>
    <tr>
      <td><strong>Prioridade</strong></td>
      <td>Alta</td>
    </tr>
    <tr>
      <td><strong>Risco</strong></td>
      <td>Baixo</td>
    </tr>
    <tr>
      <td><strong>Pre-condições / Suposições</strong></td>
      <td>
        1. O Secretário sabe o número de registro do Aluno na Federação, ou sabe outras informações para que possa localizá-lo no sistema;<br>
        2. O secretário está com o sistema iniciado na tela principal.
      </td>
    </tr>
    <tr>
      <td><strong>Trigger</strong></td>
      <td>Mudanças nos dados pessoais do Aluno são notificados ao Secretário por Professor ou Aluno.</td>
    </tr>
    <tr>
      <td><strong>Fluxo Principal</strong></td>
      <td>
        1. O Secretário seleciona a opção “Editar Aluno” no sistema;<br>
        2. O Sistema exibe a tela de atualização de alunos;<br>
        3. O Secretário fornece ao sistema o número de registro do aluno a ser atualizado ou seleciona o registro do aluno;<br>
        4. O Sistema exibe os dados do Aluno a ser atualizado;<br>
        5. O Secretário fornece os novos dados do Aluno;<br>
        6. O Secretário seleciona a opção “Atualizar”;<br>
        7. O Sistema confirma a atualização dos dados do Aluno;
      </td>
    </tr>
    <tr>
      <td><strong>Fluxo Alternativo</strong></td>
      <td>
        3.a. O Secretário não sabe o número de registro do Aluno<br>
        3.a.1 O Secretário seleciona a opção “Buscar Aluno”<br>
        3.a.2 O Sistema mostra a tela de busca de alunos;<br>
        3.a.3 O Secretário fornece ao sistema os dados que ele já sabe sobre o aluno;<br>
        3.a.4 O Secretário seleciona a opção “Buscar”;<br>
        3.a.5 De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis alunos que o Secretário estava procurando.<br>
        3.a.6 O Secretário seleciona o Aluno que está procurando<br><br>
        6.a Dados inválidos foram fornecidos<br>
        6.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos;<br>
        6.a.2 Retorna para o passo 3.<br><br>
        6.b Dados obrigatórios não foram fornecidos<br>
        6.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos;<br>
        6.b.2 Retorna para o passo 3.
      </td>
    </tr>
    <tr>
      <td><strong>Pós-condições</strong></td>
      <td>O Sistema confirma a atualização dos dados do Aluno.</td>
    </tr>
  </tbody>
</table>

<table>
<tr>
   <td>ID Cenário</td>
   <td></td>
   <td></td>
   <td></td>
</tr>
<tr>
   <td>Cenário 1</td>
   <td>Fluxo Principal</td>
   <td></td>
   <td></td>
</tr>
<tr>
   <td>Cenário 2</td>
   <td>Fluxo Principal</td>
   <td>Fluxo Principal 1</td>
   <td></td>
</tr>
<tr>
   <td>Cenário 3</td>
   <td>Fluxo Principal</td>
   <td>Fluxo Alternativo 2</td>
   <td></td>
</tr>
<tr>
   <td>Cenário 4</td>
   <td>Fluxo Principal</td>
   <td>Fluxo Alternativo 3</td>
   <td></td>
</tr>
<tr>
   <td>Cenário 5</td>
   <td>Fluxo Principal</td>
   <td>Fluxo Alternativo 1</td>
   <td>Fluxo Alternativo 2</td>
</tr>
<tr>
   <td>Cenário 6</td>
   <td>Fluxo Principal</td>
   <td>Fluxo Alternativo 1</td>
   <td>Fluxo Alternativo 3</td>
</tr>
</table>

<table border="1" cellpadding="10" cellspacing="0" style="border-collapse: collapse; width: 100%; text-align: left;">
  <thead>
    <tr>
      <th colspan="2" style="background-color: #f2f2f2; text-align: center; font-size: 18px;">UC003 - Apagar Aluno</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Descrição</strong></td>
      <td>Caso de uso a qual o ator apaga um aluno do sistema.</td>
    </tr>
    <tr>
      <td><strong>Ator(es)</strong></td>
      <td>Secretário</td>
    </tr>
    <tr>
      <td><strong>Prioridade</strong></td>
      <td>Média</td>
    </tr>
    <tr>
      <td><strong>Risco</strong></td>
      <td>Alta</td>
    </tr>
    <tr>
      <td><strong>Pre-condições / Suposições</strong></td>
      <td>
        1. O Secretário sabe alguma informação do Aluno para ser possível apaga-lo do sistema.<br>
        2. Necessário que o sistema tenha alunos cadastrados.
      </td>
    </tr>
    <tr>
      <td><strong>Trigger</strong></td>
      <td>O Aluno ou Professor solicita ao secretário desligamento do Aluno.</td>
    </tr>l
    <tr>
      <td><strong>Fluxo Principal</strong></td>      <td>
1. O secretário clica na opção de "Apagar Aluno" no sistema.<br/>
2. O sistema mostra uma tela para que o secretário possa selecionar o aluno que seja apagar do sistema.<br/>
3. O secretário seleciona o aluno que deseja apagar.<br/>
4. O sistema exibe uma tela de confirmação de ação.<br/>
5. O secretário confirma que deseja apagar o aluno do sistema.<br/>
6. O sistema apaga o aluno do sistema.<br/>
7. O sistema mostra uma mensagem de sucesso para o secretário.<br/>
</td>
    </tr>
    <tr>
      <td><strong>Fluxo Alternativo</strong></td>
      <td>
5a. O secretário desiste de excluir o registro do aluno.<br/>
5.a.1 O secretário seleciona a opção de cancelar exclusão devido a algum tipo de engano.<br/>
</td>
    </tr>
    <tr>
      <td><strong>Pós-condições</strong></td>
      <td>O sistema exclui o registro do aluno selecionado.</td>
    </tr>
  </tbody>
</table>

<table>
<tr>
   <td>ID Cenário</td>
   <td></td>
   <td></td>
</tr>
<tr>
   <td>Cenário 1</td>
   <td>Fluxo Principal</td>
   <td></td>
</tr>
<tr>
   <td>Cenário 2</td>
   <td>Fluxo Principal</td>
   <td>Fluxo Alternativo 1</td>
</tr>
</table>


<table border="1" cellpadding="10" cellspacing="0" style="border-collapse: collapse; width: 100%; text-align: left;">
  <thead>
    <tr>
      <th colspan="2" style="background-color: #f2f2f2; text-align: center; font-size: 18px;">UC004 - Buscar Aluno</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Descrição</strong></td>
      <td>Pesquisa por alunos cadastrados no sistema.</td>
    </tr>
    <tr>
      <td><strong>Ator(es)</strong></td>
      <td>Secretário</td>
    </tr>
    <tr>
      <td><strong>Prioridade</strong></td>
      <td>Alta</td>
    </tr>
    <tr>
      <td><strong>Risco</strong></td>
      <td>Baixo</td>
    </tr>
    <tr>
      <td><strong>Pre-condições / Suposições</strong></td>
      <td>
        1. Já existem alunos cadastrados no sistema;<br>
        2. O secretário já sabe qual aluno vai buscar e algumas informações sobre ele;<br>
        3. O secretário está com o sistema iniciado na tela principal.
      </td>
    </tr>
    <tr>
      <td><strong>Trigger</strong></td>
      <td>O Secretário necessita dos dados de um aluno; Atualização de aluno.</td>
    </tr>
    <tr>
      <td><strong>Fluxo Principal</strong></td>      <td>
        1. O Secretário seleciona a opção “Buscar Aluno” no sistema;<br>
        2. O Sistema exibe a tela de busca de alunos;<br>
        3. O Secretário fornece ao sistema o número de registro do aluno;<br>
        4. O Secretário seleciona a opção “Buscar”;<br>
        5. O sistema exibe o aluno referente à aquele número de registro.<br>
      </td>
    </tr>
    <tr>
      <td><strong>Fluxo Alternativo</strong></td>
      <td>
        4.a O Sistema não encontrou nenhum Aluno com os dados informados<br>
        4.a.1 O Sistema informa que nenhum aluno foi encontrado com os dados fornecidos;<br>
        4.a.2 Retorna para o passo 2.
      </td>
    </tr>
    <tr>
      <td><strong>Pós-condições</strong></td>
      <td>O Sistema retorna a lista de alunos encontrados ou uma mensagem de erro.</td>
    </tr>
  </tbody>
</table>

<table>
<tr>
   <td>ID Cenário</td>
   <td></td>
   <td></td>
</tr>
<tr>
   <td>Cenário 1</td>
   <td>Fluxo Principal</td>
   <td></td>
</tr>
<tr>
   <td>Cenário 2</td>
   <td>Fluxo Principal</td>
   <td>Fluxo Alternativo 1</td>
</tr>
</table>

<table border="1" cellpadding="10" cellspacing="0" style="border-collapse: collapse; width: 100%; text-align: left;">
  <thead>
    <tr>
      <th colspan="2" style="background-color: #f2f2f2; text-align: center; font-size: 18px;">UC005 - Adicionar Professor</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Descrição</strong></td>
      <td>Registra um professor no sistema.</td>
    </tr>
    <tr>
      <td><strong>Ator(es)</strong></td>
      <td>Secretário</td>
    </tr>
    <tr>
      <td><strong>Prioridade</strong></td>
      <td>Alta</td>
    </tr>
    <tr>
      <td><strong>Risco</strong></td>
      <td>Baixo</td>
    </tr>
    <tr>
      <td><strong>Pre-condições / Suposições</strong></td>
      <td>
        1. O secretário está com o sistema iniciado na tela principal;<br>
        2. O Professor foi autorizado pela Federação para ministrar aulas de judô.
      </td>
    </tr>
    <tr>
      <td><strong>Trigger</strong></td>
      <td>O Professor solicita ao secretário sua filiação.</td>
    </tr>
    <tr>
      <td><strong>Fluxo Principal</strong></td>      <td>
        1. O Secretário seleciona a opção “Novo Professor” no sistema;<br>
        2. Se o Professor já tem registro no Sistema como Aluno:<br>
        &nbsp;&nbsp;&nbsp;2.1 O Secretário seleciona a opção “Buscar Filiado”;<br>
        &nbsp;&nbsp;&nbsp;2.2 O Sistema mostra a tela de busca de filiados;<br>
        &nbsp;&nbsp;&nbsp;2.3 O Secretário informa os dados que sabe sobre o Professor;<br>
        &nbsp;&nbsp;&nbsp;2.4 O Secretário seleciona a opção “Buscar”;<br>
        &nbsp;&nbsp;&nbsp;2.5 O Sistema mostra uma lista de possíveis Professores;<br>
        &nbsp;&nbsp;&nbsp;2.6 O Secretário seleciona o professor que está procurando;<br>
        3. Senão:<br>
        &nbsp;&nbsp;&nbsp;3.1 O Secretário insere os dados do Professor no Sistema;<br>
        4. O Secretário insere as Entidades em que o professor ministra aulas;<br>
        5. O Secretário seleciona a opção “Confirmar Cadastro”;<br>
        6. O Sistema confirma o cadastro do Professor e informa o número de filiado do mesmo.
      </td>
    </tr>
    <tr>
      <td><strong>Fluxo Alternativo</strong></td>
      <td>
        5.a Dados inválidos foram fornecidos<br>
        &nbsp;&nbsp;&nbsp;3.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos;<br>
        &nbsp;&nbsp;&nbsp;3.a.2 Retorna para o passo 3.<br>
        5.b Dados obrigatórios não foram fornecidos<br>
        &nbsp;&nbsp;&nbsp;3.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos;<br>
        &nbsp;&nbsp;&nbsp;3.b.2 Retorna para o passo 3.
      </td>
    </tr>
    <tr>
      <td><strong>Pós-condições</strong></td>
      <td>O Sistema confirma a filiação do Professor e emite o número de filiado.</td>
    </tr>
  </tbody>
</table>

<table>
<tr>
   <td>ID Cenário</td>
   <td></td>
   <td></td>
</tr>
<tr>
   <td>Cenário 1</td>
   <td>Fluxo Principal</td>
   <td></td>
</tr>
<tr>
   <td>Cenário 2</td>
   <td>Fluxo Principal</td>
   <td>Fluxo Alternativo 1</td>
</tr>
<tr>
   <td>Cenário 2</td>
   <td>Fluxo Principal</td>
   <td>Fluxo Alternativo 2</td>
</tr>
</table>

<table border="1" cellpadding="10" cellspacing="0" style="border-collapse: collapse; width: 100%; text-align: left;">
  <thead>
    <tr>
      <th colspan="2" style="background-color: #f2f2f2; text-align: center; font-size: 18px;">UC006 - Atualizar Professor</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Descrição</strong></td>
      <td>Atualiza os dados pessoais de um professor previamente cadastrado no sistema.</td>
    </tr>
    <tr>
      <td><strong>Ator(es)</strong></td>
      <td>Secretário</td>
    </tr>
    <tr>
      <td><strong>Prioridade</strong></td>
      <td>Alta</td>
    </tr>
    <tr>
      <td><strong>Risco</strong></td>
      <td>Baixo</td>
    </tr>
    <tr>
      <td><strong>Pre-condições / Suposições</strong></td>
      <td>
        1. O Secretário sabe o número de registro do Professor, ou sabe outras informações para que possa localizá-lo no sistema;<br>
        2. O Secretário está com o sistema iniciado na tela principal.
      </td>
    </tr>
    <tr>
      <td><strong>Trigger</strong></td>
      <td>Mudanças nos dados pessoais do Professor são notificados ao Secretário pelo mesmo.</td>
    </tr>
    <tr>
      <td><strong>Fluxo Principal</strong></td>      <td>
        1. O Secretário seleciona a opção “Editar Professor” no sistema;<br>
        2. O Sistema exibe a tela de atualização de professores;<br>
        3. O Secretário fornece ao sistema o número de registro do Professor a ser atualizado;<br>
        4. O Sistema exibe os dados do Professor a ser atualizado;<br>
        5. O Secretário fornece os novos dados do Professor;<br>
        6. O Secretário seleciona a opção “Atualizar”;<br>
        7. O Sistema confirma a atualização dos dados do Professor.
      </td>
    </tr>
    <tr>
      <td><strong>Fluxo Alternativo</strong></td>
      <td>
        3.a O Secretário não sabe o número de registro do Professor<br>
        &nbsp;&nbsp;&nbsp;3.a.1 O Secretário seleciona a opção “Buscar Professor”;<br>
        &nbsp;&nbsp;&nbsp;3.a.2 O Sistema mostra a tela de busca de professores;<br>
        &nbsp;&nbsp;&nbsp;3.a.3 O Secretário fornece ao sistema os dados que ele já sabe sobre o professor;<br>
        &nbsp;&nbsp;&nbsp;3.a.4 O Secretário seleciona a opção “Buscar”;<br>
        &nbsp;&nbsp;&nbsp;3.a.5 De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis professores que o Secretário estava procurando;<br>
        &nbsp;&nbsp;&nbsp;3.a.6 O Secretário seleciona o Professor que está procurando;<br>
        6.a Dados inválidos foram fornecidos<br>
        &nbsp;&nbsp;&nbsp;6.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos;<br>
        &nbsp;&nbsp;&nbsp;6.a.2 Retorna para o passo 3.<br>
        6.b Dados obrigatórios não foram fornecidos<br>
        &nbsp;&nbsp;&nbsp;6.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos;<br>
        &nbsp;&nbsp;&nbsp;6.b.2 Retorna para o passo 3.
      </td>
    </tr>
    <tr>
      <td><strong>Pós-condições</strong></td>
      <td>Os dados do Professor são atualizados no sistema.</td>
    </tr>
  </tbody>
</table>

<table>
<tr>
   <td>ID Cenário</td>
   <td></td>
   <td></td>
</tr>
<tr>
   <td>Cenário 1</td>
   <td>Fluxo Principal</td>
   <td></td>
</tr>
<tr>
   <td>Cenário 2</td>
   <td>Fluxo Principal</td>
   <td>Fluxo Alternativo 1</td>
</tr>
<tr>
   <td>Cenário 2</td>
   <td>Fluxo Principal</td>
   <td>Fluxo Alternativo 2</td>
</tr>
</table>

<table border="1" cellpadding="10" cellspacing="0" style="border-collapse: collapse; width: 100%; text-align: left;">
  <thead>
    <tr>
      <th colspan="2" style="background-color: #f2f2f2; text-align: center; font-size: 18px;">UC007 - Apagar Professor</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Descrição</strong></td>
      <td>Caso de uso a qual o ator apaga um professor do sistema.</td>
    </tr>
    <tr>
      <td><strong>Ator(es)</strong></td>
      <td>Secretário</td>
    </tr>
    <tr>
      <td><strong>Prioridade</strong></td>
      <td>Média</td>
    </tr>
    <tr>
      <td><strong>Risco</strong></td>
      <td>Alta</td>
    </tr>
    <tr>
      <td><strong>Pre-condições / Suposições</strong></td>
      <td>
        1. O Secretário sabe alguma informação do Professor para ser possível apaga-lo do sistema.<br>
        2. Necessário que o sistema tenha professores cadastrados.
      </td>
    </tr>
    <tr>
      <td><strong>Trigger</strong></td>
      <td>O Professor ou federação solicita ao secretário desligamento do Professor.</td>
    </tr>l
    <tr>
      <td><strong>Fluxo Principal</strong></td>      <td>
1. O secretário clica na opção de "Excluir Professor" no sistema.<br/>
2. O sistema mostra uma tela para que o secretário possa selecionar o professor que seja apagar do sistema.<br/>
3. O secretário seleciona o professor que deseja apagar.<br/>
4. O sistema exibe uma tela de confirmação de ação.<br/>
5. O secretário confirma que deseja apagar o professor do sistema.<br/>
6. O sistema apaga o professor do sistema.<br/>
7. O sistema mostra uma mensagem de sucesso para o secretário.<br/>
</td>
    </tr>
    <tr>
      <td><strong>Fluxo Alternativo</strong></td>
      <td>
5a. O secretário desiste de excluir o registro do professor.<br/>
5.a.1 O secretário seleciona a opção de cancelar exclusão devido a algum tipo de engano.<br/>
</td>
    </tr>
    <tr>
      <td><strong>Pós-condições</strong></td>
      <td>O sistema exclui o registro do professor selecionado.</td>
    </tr>
  </tbody>
</table>

<table>
<tr>
   <td>ID Cenário</td>
   <td></td>
   <td></td>
</tr>
<tr>
   <td>Cenário 1</td>
   <td>Fluxo Principal</td>
   <td></td>
</tr>
<tr>
   <td>Cenário 2</td>
   <td>Fluxo Principal</td>
   <td>Fluxo Alternativo 1</td>
</tr>
</table>

<table border="1" cellpadding="10" cellspacing="0" style="border-collapse: collapse; width: 100%; text-align: left;">
  <thead>
    <tr>
      <th colspan="2" style="background-color: #f2f2f2; text-align: center; font-size: 18px;">UC008 - Buscar Professor</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Descrição</strong></td>
      <td>Pesquisa por professores cadastrados no sistema</td>
    </tr>
    <tr>
      <td><strong>Ator(es)</strong></td>
      <td>Secretário</td>
    </tr>
    <tr>
      <td><strong>Prioridade</strong></td>
      <td>Alta</td>
    </tr>
    <tr>
      <td><strong>Risco</strong></td>
      <td>Baixo</td>
    </tr>
    <tr>
      <td><strong>Pre-condições / Suposições</strong></td>
      <td>
        1. Já existem professores cadastrados no sistema;<br>
        2. O secretário já sabe qual professor vai buscar e algumas dados sobre ele;<br>
        3. O secretário está com o sistema iniciado na tela principal.
      </td>
    </tr>
    <tr>
      <td><strong>Trigger</strong></td>
      <td>O Secretário necessita dos dados de um professor; Atualização de professor.</td>
    </tr>
    <tr>
      <td><strong>Fluxo Principal</strong></td>      <td>
        1. O Secretário seleciona a opção “Buscar Professor” no sistema;<br>
        2. O Sistema exibe a tela de busca de professores;<br>
        3. O Secretário fornece ao sistema os dados que ele já sabe sobre o professor;<br>
        4. O Secretário seleciona a opção “Buscar”;<br>
        5. De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis professores que o Secretário estava procurando.
      </td>
    </tr>
    <tr>
      <td><strong>Fluxo Alternativo</strong></td>
      <td>
        4.a O Sistema não encontrou nenhum Professor com os dados informados<br>
        &nbsp;&nbsp;&nbsp;4.a.1 O Sistema informa que nenhum professor foi encontrado com os dados fornecidos;<br>
        &nbsp;&nbsp;&nbsp;4.a.2 Retorna para o passo 2.
      </td>
    </tr>
    <tr>
      <td><strong>Pós-condições</strong></td>
      <td>O sistema retorna a lista de professores com os dados fornecidos, ou a mensagem de erro caso não encontre nenhum resultado.</td>
    </tr>
  </tbody>
</table>

<table>
<tr>
   <td>ID Cenário</td>
   <td></td>
   <td></td>
</tr>
<tr>
   <td>Cenário 1</td>
   <td>Fluxo Principal</td>
   <td></td>
</tr>
<tr>
   <td>Cenário 2</td>
   <td>Fluxo Principal</td>
   <td>Fluxo Alternativo 1</td>
</tr>
</table>


<table border="1" cellpadding="10" cellspacing="0" style="border-collapse: collapse; width: 100%; text-align: left;">
  <thead>
    <tr>
      <th colspan="2" style="background-color: #f2f2f2; text-align: center; font-size: 18px;">UC009 - Adicionar Entidade</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Descrição</strong></td>
      <td>Adiciona uma nova entidade ao sistema.</td>
    </tr>
    <tr>
      <td><strong>Ator(es)</strong></td>
      <td>Secretário</td>
    </tr>
    <tr>
      <td><strong>Prioridade</strong></td>
      <td>Média</td>
    </tr>
    <tr>
      <td><strong>Risco</strong></td>
      <td>Médio</td>
    </tr>
    <tr>
      <td><strong>Pre-condições / Suposições</strong></td>
      <td>1. A entidade a ser cadastrada necessita ser do ramo de judô.</td>
    </tr>
    <tr>
      <td><strong>Trigger</strong></td>
      <td>O Secretário necessita dos dados de uma entidade de judô.</td>
    </tr>
    <tr>
      <td><strong>Fluxo Principal</strong></td>      <td>
1. O secretário seleciona a opção de "Nova Entidade".<br/>
2. O sistema exibe uma tela de cadastro para preenchimento dos dados da nova entidade.<br/>
3. O secretário preenche o formulário de cadastro com os dados da entidade.<br/>
4. O secretário seleciona a opção para salvar o novo cadastro.<br/>
5. O sistema salva o novo cadastro da entidade.<br/>
6. O sistema informa ao secretário que a nova entidade foi cadastrada com sucesso.<br/>
</td>
    </tr>
    <tr>
      <td><strong>Fluxo Alternativo</strong></td>
      <td>
4.a. O secretário desiste do novo cadastro.<br/>
4.a.1 O secretário seleciona a opção cancelar o novo cadastro.<br/>

5.b. O secretário informa dados incorretos no cadastro da nova entidade.<br/>
5.b.1 O sistema informa ao secretário que existem dados incorretos.<br/>
5.b.2 O secretário ajusta os dados incorretos.<br/>
5.b.3. O secretário seleciona a opção para salvar o novo cadastro.<br/>
5.b.4. O sistema salva o novo cadastro da entidade.<br/>
5.b.5. O sistema informa ao secretário que a nova entidade foi cadastrada com sucesso.<br/>
</td>
    </tr>
    <tr>
      <td><strong>Pós-condições</strong></td>
      <td>Adiciona uma nova entidade no sistema.</td>
    </tr>
  </tbody>
</table>

<table>
<tr>
   <td>ID Cenário</td>
   <td></td>
   <td></td>
</tr>
<tr>
   <td>Cenário 1</td>
   <td>Fluxo Principal</td>
   <td></td>
</tr>
<tr>
   <td>Cenário 2</td>
   <td>Fluxo Principal</td>
   <td>Fluxo Alternativo 1</td>
</tr>
<tr>
   <td>Cenário 3</td>
   <td>Fluxo Principal</td>
   <td>Fluxo Alternativo 2</td>
</tr>
</table>

<table border="1" cellpadding="10" cellspacing="0" style="border-collapse: collapse; width: 100%; text-align: left;">
  <thead>
    <tr>
      <th colspan="2" style="background-color: #f2f2f2; text-align: center; font-size: 18px;">UC010 – Atualizar Entidade</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Descrição</strong></td>
      <td>Atualiza os dados de uma Entidade previamente cadastrada no sistema.</td>
    </tr>
    <tr>
      <td><strong>Ator(es)</strong></td>
      <td>Secretário</td>
    </tr>
    <tr>
      <td><strong>Prioridade</strong></td>
      <td>Alta</td>
    </tr>
    <tr>
      <td><strong>Risco</strong></td>
      <td>Baixo</td>
    </tr>
    <tr>
      <td><strong>Pre-condições / Suposições</strong></td>
      <td>1. O Secretário está com o sistema iniciado na tela principal.</td>
    </tr>
    <tr>
      <td><strong>Trigger</strong></td>
      <td>Mudanças nos dados da Entidade são notificados ao Secretário.</td>
    </tr>
    <tr>
      <td><strong>Fluxo Principal</strong></td>      <td>
        1. O Secretário seleciona a opção “Editar Entidade” no sistema;<br>
        2. O Sistema exibe a tela de atualização de entidades;<br>
        3. O Secretário fornece ao sistema o nome da Entidade a ser atualizada;<br>
        4. O Sistema exibe os dados da Entidade a ser atualizada;<br>
        5. O Secretário fornece os novos dados da Entidade;<br>
        6. O Secretário seleciona a opção “Atualizar Dados”;<br>
        7. O Sistema confirma a atualização dos dados da Entidade.<br>
      </td>
    </tr>
    <tr>
      <td><strong>Fluxo Alternativo</strong></td>
      <td>
        3.a. O Secretário não sabe o número de registro da Entidade<br>
        &nbsp;&nbsp;&nbsp;3.a.1 O Secretário seleciona a opção “Procurar Entidade”;<br>
        &nbsp;&nbsp;&nbsp;3.a.2 O Sistema mostra a tela de busca de entidades;<br>
        &nbsp;&nbsp;&nbsp;3.a.3 O Secretário fornece ao sistema os dados que ele já sabe sobre a entidade;<br>
        &nbsp;&nbsp;&nbsp;3.a.4 O Secretário seleciona a opção “Buscar”;<br>
        &nbsp;&nbsp;&nbsp;3.a.5 De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis entidades que o Secretário estava procurando;<br>
        &nbsp;&nbsp;&nbsp;3.a.6 O Secretário seleciona a Entidade que está procurando.<br><br>
        6.a Dados inválidos foram fornecidos<br>
        &nbsp;&nbsp;&nbsp;6.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos;<br>
        &nbsp;&nbsp;&nbsp;6.a.2 Retorna para o passo 3.<br><br>
        6.b Dados obrigatórios não foram fornecidos<br>
        &nbsp;&nbsp;&nbsp;6.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos;<br>
        &nbsp;&nbsp;&nbsp;6.b.2 Retorna para o passo 3.
      </td>
    </tr>
    <tr>
      <td><strong>Pós-condições</strong></td>
      <td>O sistema confirma a atualização dos dados da entidade.</td>
    </tr>
  </tbody>
</table>

<table>
<tr>
   <td>ID Cenário</td>
   <td></td>
   <td></td>
</tr>
<tr>
   <td>Cenário 1</td>
   <td>Fluxo Principal</td>
   <td></td>
</tr>
<tr>
   <td>Cenário 2</td>
   <td>Fluxo Principal</td>
   <td>Fluxo Alternativo 1</td>
</tr>
<tr>
   <td>Cenário 3</td>
   <td>Fluxo Principal</td>
   <td>Fluxo Alternativo 2</td>
</tr>
<tr>
   <td>Cenário 4</td>
   <td>Fluxo Principal</td>
   <td>Fluxo Alternativo 3</td>
</tr>
</table>

<table border="1" cellpadding="10" cellspacing="0" style="border-collapse: collapse; width: 100%; text-align: left;">
  <thead>
    <tr>
      <th colspan="2" style="background-color: #f2f2f2; text-align: center; font-size: 18px;">UC011 - Apagar Entidade</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Descrição</strong></td>
      <td>Caso de uso a qual o ator apaga uma entidade do sistema.</td>
    </tr>
    <tr>
      <td><strong>Ator(es)</strong></td>
      <td>Secretário</td>
    </tr>
    <tr>
      <td><strong>Prioridade</strong></td>
      <td>Média</td>
    </tr>
    <tr>
      <td><strong>Risco</strong></td>
      <td>Alta</td>
    </tr>
    <tr>
      <td><strong>Pre-condições / Suposições</strong></td>
      <td>
        1. O Secretário sabe alguma informação da entidade para ser possível apaga-la do sistema.<br>
        2. Necessário que o sistema tenha entidades cadastradas.
      </td>
    </tr>
    <tr>
      <td><strong>Trigger</strong></td>
      <td>O Solicitação ao secretário para desligamento de uma entidade.</td>
    </tr>l
    <tr>
      <td><strong>Fluxo Principal</strong></td>      <td>
1. O secretário clica na opção de "Excluir Entidade" no sistema.<br/>
2. O sistema mostra uma tela para que o secretário possa selecionar a entidade que seja apagar do sistema.<br/>
3. O secretário seleciona a entidade que deseja apagar.<br/>
4. O sistema exibe uma tela de confirmação de ação.<br/>
5. O secretário confirma que deseja apagar a entidade do sistema.<br/>
6. O sistema apaga a entidade do sistema.<br/>
7. O sistema mostra uma mensagem de sucesso para o secretário.<br/>
</td>
    </tr>
    <tr>
      <td><strong>Fluxo Alternativo</strong></td>
      <td>
5a. O secretário desiste de excluir o registro da entidade.<br/>
5.a.1 O secretário seleciona a opção de cancelar exclusão devido a algum tipo de engano.<br/>
</td>
    </tr>
    <tr>
      <td><strong>Pós-condições</strong></td>
      <td>O sistema exclui o registro da entidade selecionado.</td>
    </tr>
  </tbody>
</table>

<table>
<tr>
   <td>ID Cenário</td>
   <td></td>
   <td></td>
</tr>
<tr>
   <td>Cenário 1</td>
   <td>Fluxo Principal</td>
   <td></td>
</tr>
<tr>
   <td>Cenário 2</td>
   <td>Fluxo Principal</td>
   <td>Fluxo Alternativo 1</td>
</tr>
</table>

<table border="1" cellpadding="10" cellspacing="0" style="border-collapse: collapse; width: 100%; text-align: left;">
  <thead>
    <tr>
      <th colspan="2" style="background-color: #f2f2f2; text-align: center; font-size: 18px;">UC012 – Buscar Entidade</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Descrição</strong></td>
      <td>Pesquisa por entidades cadastradas no sistema</td>
    </tr>
    <tr>
      <td><strong>Ator(es)</strong></td>
      <td>Secretário</td>
    </tr>
    <tr>
      <td><strong>Prioridade</strong></td>
      <td>Alta</td>
    </tr>
    <tr>
      <td><strong>Risco</strong></td>
      <td>Baixo</td>
    </tr>
    <tr>
      <td><strong>Pre-condições / Suposições</strong></td>
      <td>1. Já existem entidades cadastradas no sistema;<br>2. O secretário já sabe qual entidade vai buscar e algumas dados sobre ela;<br>3. O secretário está com o sistema iniciado na tela principal.</td>
    </tr>
    <tr>
      <td><strong>Trigger</strong></td>
      <td>O Secretário necessita dos dados de uma entidade; Atualização de entidade;</td>
    </tr>
    <tr>
      <td><strong>Fluxo Principal</strong></td>      <td>
        1. O Secretário seleciona a opção “Pesquisar Entidades” no sistema;<br>
        2. O Sistema exibe a tela de busca de entidades;<br>
        3. O Secretário fornece ao sistema os dados que ele já sabe sobre a entidade;<br>
        4. O Secretário seleciona a opção “Buscar”;<br>
        5. De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis entidades que o Secretário estava procurando.
      </td>
    </tr>
    <tr>
      <td><strong>Fluxo Alternativo</strong></td>
      <td>
        4.a O Sistema não encontrou nenhuma Entidade com os dados informados<br>
        &nbsp;&nbsp;&nbsp;4.a.1 O Sistema informa que nenhuma Entidade foi encontrada com os dados fornecidos;<br>
        &nbsp;&nbsp;&nbsp;4.a.2 Retorna para o passo 2.
      </td>
    </tr>
    <tr>
      <td><strong>Pós-condições</strong></td>
      <td>O sistema retorna a lista de entidades encontradas ou uma mensagem indicando que nenhuma foi localizada.</td>
    </tr>
  </tbody>
</table>

<table>
<tr>
   <td>ID Cenário</td>
   <td></td>
   <td></td>
</tr>
<tr>
   <td>Cenário 1</td>
   <td>Fluxo Principal</td>
   <td></td>
</tr>
<tr>
   <td>Cenário 2</td>
   <td>Fluxo Principal</td>
   <td>Fluxo Alternativo 1</td>
</tr>
</table>

<table border="1" cellpadding="10" cellspacing="0" style="border-collapse: collapse; width: 100%; text-align: left;">
  <thead>
    <tr>
      <th colspan="2" style="background-color: #f2f2f2; text-align: center; font-size: 18px;">UC013 - Emitir Relatórios</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Descrição</strong></td>
      <td>Caso de uso no qual o ator solicita que o sistema gere relatórios.</td>
    </tr>
    <tr>
      <td><strong>Ator(es)</strong></td>
      <td>Secretário</td>
    </tr>
    <tr>
      <td><strong>Prioridade</strong></td>
      <td>Baixa</td>
    </tr>
    <tr>
      <td><strong>Risco</strong></td>
      <td>Baixo</td>
    </tr>
    <tr>
      <td><strong>Pre-condições / Suposições</strong></td>
      <td></td>
    </tr>
    <tr>
      <td><strong>Trigger</strong></td>
      <td>Necessidade de gerar relatórios.</td>
    </tr>
    <tr>
      <td><strong>Fluxo Principal</strong></td>
      <td>
1. O secretário seleciona a opção de "Emitir Relatórios".<br/>
2. O sistema exibe os relatórios disponíveis.<br/>
3. O secretário seleciona o relatório que deseja.<br/>
4. O secretário confirma a impressão.<br/>
5. O sistema gera o relatório selecionado.<br/></td>
    </tr>
    <tr>
      <td><strong>Fluxo Alternativo</strong></td>
    </tr>
    <tr>
      <td><strong>Pós-condições</strong></td>
      <td>Relatório gerado pelo sistema.</td>
    </tr>
  </tbody>
</table>

<table>
<tr>
   <td>ID Cenário</td>
   <td></td>
   <td></td>
</tr>
<tr>
   <td>Cenário 1</td>
   <td>Fluxo Principal</td>
   <td></td>
</tr>
</table>

<table border="1" cellpadding="10" cellspacing="0" style="border-collapse: collapse; width: 100%; text-align: left;">
  <thead>
    <tr>
      <th colspan="2" style="background-color: #f2f2f2; text-align: center; font-size: 18px;">UC014 - Emitir de Carteira de Filiado</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Descrição</strong></td>
      <td>O sistema emite a carteira de filiado para alunos e professores</td>
    </tr>
    <tr>
      <td><strong>Ator(es)</strong></td>
      <td>Secretário</td>
    </tr>
    <tr>
      <td><strong>Prioridade</strong></td>
      <td>Média</td>
    </tr>
    <tr>
      <td><strong>Risco</strong></td>
      <td>Baixo</td>
    </tr>
    <tr>
      <td><strong>Pre-condições / Suposições</strong></td>
      <td>1. O aluno ou professor deve ter um registro no sistema.</td>
    </tr>
    <tr>
      <td><strong>Trigger</strong></td>
      <td>Necessidade de gerar uma carteira de filiado</td>
    </tr>
    <tr>
      <td><strong>Fluxo Principal</strong></td>      <td>
1. O secretário seleciona a opção para "Emitir Carteira de Filiado".<br/>
2. O sistema exibe a tela para selecionar o registro de aluno ou professor.<br/>
3. O secretário seleciona o registro desejado para emissão da carteira de filiado.<br/>
4. O secretário confirma que deseja emitir a carteira de filiado para aquele registro.<br/>
5. O sistema gera a carteira de filiado.<br/>
</td>
    </tr>
    <tr>
      <td><strong>Fluxo Alternativo</strong></td>
      <td>
5.a. Dados faltantes no cadastro".<br/>
5.a.1 O sistema informa que existem dados faltantes ou incorretos no cadastro para a emissão da carteira de filiação.<br/>
</td>
    </tr>
    <tr>
      <td><strong>Pós-condições</strong></td>
      <td>Carteira de filiado gerada.</td>
    </tr>
  </tbody>
</table>

<table>
<tr>
   <td>ID Cenário</td>
   <td></td>
   <td></td>
</tr>
<tr>
   <td>Cenário 1</td>
   <td>Fluxo Principal</td>
   <td></td>
</tr>
<tr>
   <td>Cenário 2</td>
   <td>Fluxo Principal</td>
   <td>Fluxo Alternativo 1</td>
</tr>
</table>

<table border="1" cellpadding="10" cellspacing="0" style="border-collapse: collapse; width: 100%; text-align: left;">
  <thead>
    <tr>
      <th colspan="2" style="background-color: #f2f2f2; text-align: center; font-size: 18px;">UC015 - Relatório de aniversariantes do mês</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Descrição</strong></td>
      <td>O sistema gera um relatório com aniversariantes do mês entre alunos e professores.</td>
    </tr>
    <tr>
      <td><strong>Ator(es)</strong></td>
      <td>Secretário</td>
    </tr>
    <tr>
      <td><strong>Prioridade</strong></td>
      <td>Baixa</td>
    </tr>
    <tr>
      <td><strong>Risco</strong></td>
      <td>Baixo</td>
    </tr>
    <tr>
      <td><strong>Pre-condições / Suposições</strong></td>
      <td>1. Ter alunos e/ou professores cadastrados com suas datas de nascimento informadas.</td>
    </tr>
    <tr>
      <td><strong>Trigger</strong></td>
      <td>Necessidade de saber os aniversariantes do mês entre alunos e/ou professores.</td>
    </tr>
    <tr>
      <td><strong>Fluxo Principal</strong></td>
      <td>
1. O secretário seleciona a opção de "Relatório de Aniversariantes".<br/>
2. O secretário confirma que deseja gerar o relatório de aniversariantes.<br/>
3. O sistema gera um relatório com registros de alunos e/ou professores que fazem aniversário no mês atual.
</td>
    </tr>
    <tr>
      <td><strong>Fluxo Alternativo</strong></td>
      <td></td>
    </tr>
    <tr>
      <td><strong>Pós-condições</strong></td>
      <td>Relatório de aniversariantes gerado.</td>
    </tr>
  </tbody>
</table>

<table>
<tr>
   <td>ID Cenário</td>
   <td></td>
   <td></td>
</tr>
<tr>
   <td>Cenário 1</td>
   <td>Fluxo Principal</td>
   <td></td>
</tr>
</table>
