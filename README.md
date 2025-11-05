# TPC-7-
#tpc7 - parte 1

#alínea a) - Lista formada pelos elementos que não são comuns à lista
lista1 = [1, 2, 3, 4, 5]
lista2 = [4, 5, 6, 7, 8]

ncomuns = [x for x in lista1 + lista2 if (x not in lista1) or (x not in lista2)]

print(ncomuns) 

#alínea b) - lista formada pelas palavras do texto compostos por mais de 3 letras
texto = """Vivia há já não poucos anos algures num concelho do Ribatejo um pequeno lavrador e negociante de gado chamado Manuel Peres Vigário"""

lista = [palavra for palavra in texto.split() if len(palavra) > 3]
print(lista)

#línea c) - lista formada por partes do tipo (índice, valor) com os valores da lista dada:
lista = ['anaconda', 'burro', 'cavalo', 'macaco']

listaRes = [(i, valor) for i, valor in enumerate(lista, start=1)]
print(listaRes)

#tpc7 - parte 2
#a) Contar ocorrências de uma substring sem sobreposição

def strCount(s, subs):
    count = 0
    i = 0
    while i <= len(s) - len(subs):
        if s[i:i+len(subs)] == subs:
            count += 1
            i += len(subs)  
        else:
            i += 1
    return count

print(strCount("catcowcat", "cat")) 
print(strCount("catcowcat", "cow")) 
print(strCount("catcowcat", "dog")) 

#b) Produto dos 3 menores inteiros da lista

def produtoM3(lista):
    lista_ordenada = sorted(lista)
    return lista_ordenada[0] * lista_ordenada[1] * lista_ordenada[2]

print(produtoM3([12,3,7,10,12,8,9]))  

#c) Reduzir um número repetidamente somando os dígitos até ficar com 1 dígito

def reduxInt(n):
    while n > 9:
        soma = 0
        for dig in str(n):
            soma += int(dig)
        n = soma
    return n

print(reduxInt(38))   
print(reduxInt(777))  

#d) Indicar o índice da primeira ocorrência de uma string dentro de outra

def myIndexOf(s1, s2):
    for i in range(len(s1) - len(s2) + 1):
        if s1[i:i+len(s2)] == s2:
            return i
    return -1

print(myIndexOf("Hoje está um belo dia de sol!", "belo"))  
print(myIndexOf("Hoje está um belo dia de sol!", "chuva")) 


#tpc7 - parte 3
#exemplo de rede social 

MyFaceBook = [
    {
        'id': 'p1',
        'conteudo': 'A tarefa de avaliação é talvez a mais ingrata das tarefas...',
        'autor': 'jcr',
        'dataCriacao': '2023-07-20',
        'comentarios': [
            {'comentario': 'Completamente de acordo...', 'autor': 'prh'},
            {'comentario': 'Mas há quem goste...', 'autor': 'jj'}
        ]
    },
    {
        'id': 'p2',
        'conteudo': 'Hoje está um belo dia!',
        'autor': 'jj',
        'dataCriacao': '2023-07-21',
        'comentarios': [
            {'comentario': 'Concordo!', 'autor': 'jcr'}
        ]
    }
]

#funções de manipulação e consulta da rede social

def quantosPost(redeSocial):
    return len(redeSocial)


def postsAutor(redeSocial, autor):
    return [post for post in redeSocial if post['autor'] == autor]


def autores(redeSocial):
    return sorted({post['autor'] for post in redeSocial})


def insPost(redeSocial, conteudo, autor, dataCriacao, comentarios):
    novo_id = f"p{len(redeSocial) + 1}"  
    novo_post = {
        'id': novo_id,
        'conteudo': conteudo,
        'autor': autor,
        'dataCriacao': dataCriacao,
        'comentarios': comentarios
    }
    redeSocial.append(novo_post)
    return redeSocial


def remPost(redeSocial, id):
    return [post for post in redeSocial if post['id'] != id]


def postsPorAutor(redeSocial):
    dist = {}
    for post in redeSocial:
        autor = post['autor']
        dist[autor] = dist.get(autor, 0) + 1
    return dist


def comentadoPor(redeSocial, autor):
    return [post for post in redeSocial 
            if any(com['autor'] == autor for com in post['comentarios'])]

print("Número de posts:", quantosPost(MyFaceBook))
print("Posts do autor 'jj':", postsAutor(MyFaceBook, 'jj'))
print("Lista de autores:", autores(MyFaceBook))
print("Distribuição de posts por autor:", postsPorAutor(MyFaceBook))
print("Posts comentados por 'jcr':", comentadoPor(MyFaceBook, 'jcr'))

insPost(MyFaceBook, "Novo post de teste", "prh", "2023-07-22", [])
print("Depois de inserir novo post:", quantosPost(MyFaceBook))      #inserir um novo post

MyFaceBook = remPost(MyFaceBook, "p1")
print("Depois de remover p1:", quantosPost(MyFaceBook))     #remover o post 'p1'

