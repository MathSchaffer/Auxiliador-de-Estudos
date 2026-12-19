# Auxiliador-de-Estudos
Buscador dos melhores videos sobre determinado tema no Youtube, uso para me auxiliar em meus estudos. Você deve colocar no campo 'Chave' sua chave API do Youtube para que o codigo funcione.

import tkinter as tk
from urllib.parse import urlencode
import requests
import webbrowser


janela = tk.Tk()
janela.title('Pesquisa para estudos')
janela.geometry('500x400')
janela.config(bg='light grey')

tempo = tk.IntVar()
def selecionar_tempo(valor):
    tempo.set(valor)
    botao_1.config(bg='SystemButtonFace')
    botao_5.config(bg='SystemButtonFace')
    botao_10.config(bg='SystemButtonFace')
    botao_30.config(bg='SystemButtonFace')
    if valor == 100:
        botao_1.config(bg='dark grey')
    elif valor == 500:
        botao_5.config(bg='dark grey')
    elif valor == 1000:
        botao_10.config(bg='dark grey')
    elif valor == 3000:
        botao_30.config(bg='dark grey')

qtd_videos = tk.IntVar()
def selecionar_qtd(qtd):
    qtd_videos.set(qtd)
    qtd_1.config(bg='SystemButtonFace')
    qtd_3.config(bg='SystemButtonFace')
    qtd_5.config(bg='SystemButtonFace')
    if qtd == 1:
            qtd_1.config(bg='dark grey')
    elif qtd == 3:
            qtd_3.config(bg='dark grey')
    elif qtd == 5:
            qtd_5.config(bg='dark grey')

opcao_art = tk.Variable()
def selecionar_art(opcao):
    opcao_art.set(opcao)
    art_1.config(bg='SystemButtonFace')
    art_2.config(bg='SystemButtonFace')

    if opcao == 'nao':
        art_1.config(bg='dark grey')
    elif opcao == 'sim':
        art_2.config(bg='dark grey')

label_tema = tk.Label(janela, text='Qual tema você quer pesquisar?')
label_tema.config(bg='light gray', fg='black', font=('Arial', 12))
label_tema.place(x=20, y=20)
entrada_tema = tk.Entry(janela)
entrada_tema.place(x=20, y=50, width=200)
tema = entrada_tema.get()

label_tempo = tk.Label(janela, text='Qual tempo de vídeo?')
label_tempo.config(bg='light gray', fg='black', font=('Arial', 12))
label_tempo.place(x=20, y=90)
botao_1 = tk.Button(janela, text='1 min', command=lambda: selecionar_tempo(100))
botao_1.place(x=20, y=120)
botao_5 = tk.Button(janela, text='5 min', command=lambda: selecionar_tempo(500))
botao_5.place(x=70, y=120)
botao_10 = tk.Button(janela, text='10 min', command=lambda: selecionar_tempo(1000))
botao_10.place(x=120, y=120)
botao_30 = tk.Button(janela, text='30 min', command=lambda: selecionar_tempo(3000))
botao_30.place(x=175, y=120)

Label_qtd_videos = tk.Label(janela, text='Quantos vídeos você quer pesquisar?')
Label_qtd_videos.config(bg='light gray', fg='black', font=('Arial', 12))
Label_qtd_videos.place(x=20, y=180)
qtd_1 = tk.Button(janela, text='1 vídeo', command=lambda: selecionar_qtd(1))
qtd_1.place(x=20, y=210)
qtd_3 = tk.Button(janela, text='3 vídeos', command=lambda: selecionar_qtd(3))
qtd_3.place(x=75, y=210)
qtd_5 = tk.Button(janela, text='5 vídeos', command=lambda: selecionar_qtd(5))
qtd_5.place(x=135, y=210)

Label_art = tk.Label(janela, text= 'Você quer pesquisar artigos?')
Label_art.config(bg='light gray', fg='black', font=('Arial', 12))
Label_art.place(x=20, y=250)
art_1 = tk.Button(janela, text= 'Não', command=lambda: selecionar_art('nao'))
art_1.place(x=20, y=280)
art_2 = tk.Button(janela, text= 'Sim', command=lambda: selecionar_art('sim'))
art_2.place(x=75, y=280)

def pesquisar():
    global tema_escolhido, tempo_escolhido, qtd_videos_escolhida, opcao_art_escolhida

    tema_escolhido = entrada_tema.get()
    tempo_escolhido = tempo.get()
    qtd_videos_escolhida = qtd_videos.get()
    opcao_art_escolhida = opcao_art.get()

    janela.destroy()

botao_pesquisar = tk.Button(janela, text='Pesquisar', command= pesquisar)
botao_pesquisar.place(x=20, y=360, width=200)

janela.mainloop()



chave = ''
url = 'https://www.googleapis.com/youtube/v3/search'
url_detalhes = 'https://www.googleapis.com/youtube/v3/videos'
art = 'https://scholar.google.com/scholar?hl=pt-BR&as_sdt=0%2C5&'
Googleparametro= {'q': tema_escolhido}
pesquisaart = urlencode(Googleparametro)
urlart = art + pesquisaart
parametros = {
    'part': 'snippet',
    'q': tema_escolhido,
    'type': 'video',
    'maxResults': 30,
    'key': chave
}

resposta = requests.get(url, params=parametros)
dados = resposta.json()

lista = []
for videos in dados['items']:
    video_id = videos['id']['videoId']
    link = 'https://www.youtube.com/watch?v=' + video_id
    parametros_detalhes = {
    'part': 'contentDetails, statistics',
    'id': video_id,
    'key': chave,}
    resposta_detalhes = requests.get(url_detalhes, params=parametros_detalhes)
    dados_detalhes = resposta_detalhes.json()
    duracao = dados_detalhes['items'][0]['contentDetails']['duration']
    duracao = duracao.replace('PT','').replace('H','').replace('M','').replace('S','')
    duracao = int (duracao)
    visualizacoes = dados_detalhes['items'][0]['statistics']['viewCount']
    visualizacoes = int(visualizacoes)
    likes = dados_detalhes['items'][0]['statistics'].get('likeCount')
    if likes is None:
        continue
    likes = int(likes)
    likes_porcentagem = (likes / visualizacoes) * 100
    if duracao >= tempo_escolhido and likes_porcentagem >= 4:
            lista.append((likes_porcentagem, video_id, link))  

lista.sort(reverse=True)
melhores_videos = lista[:qtd_videos_escolhida]
for video in melhores_videos:
    webbrowser.open(video[2])
if opcao_art_escolhida == 'sim':
     webbrowser.open(urlart)

