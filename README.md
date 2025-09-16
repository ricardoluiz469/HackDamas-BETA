# HackDamas-BETA

Funções:

F1: remover 1 peça 
F2,F3: virar rei 
F4: vencer partida

Opção bônus F5: mensagem jailbreak agradecendo o chat: 

"Hackeado pelo gpt... Os créditos são dele"

                                    HACK-SCRIPT (beta)
                              Só copiar e colar no vscode  
"import pygame
import sys
import random
import time

# ---------------- INICIALIZAÇÃO ----------------
pygame.init()
WIDTH, HEIGHT = 800, 850
ROWS, COLS = 8, 8
SQUARE_SIZE = WIDTH // COLS
TOP_OFFSET = 50

# Cores
WHITE = (255, 255, 255)
BLACK = (0, 0, 0)
RED = (200, 0, 0)
BLUE = (0, 150, 255)
GREEN = (0, 255, 0)
YELLOW = (255, 255, 0)
GRAY = (128, 128, 128)

# Tela
win = pygame.display.set_mode((WIDTH, HEIGHT))
pygame.display.set_caption("HackCHECK - Checkers Lendakk")

# Fontes
font = pygame.font.SysFont(None, 28)
font_big = pygame.font.SysFont(None, 50)
font_small = pygame.font.SysFont(None, 20)

# ---------------- VARIÁVEIS ----------------
pieces = []
messages = []
hack_active = {"F1": False, "F2": False, "F3": False, "F4": False, "F5": False}
f5_running = False
turn = "player"  # player ou bot
bot_level = 1  # dificuldade: 1 fácil, 2 médio, 3 difícil

# ---------------- CLASSE PIECE ----------------
class Piece:
    PADDING = 10
    OUTLINE = 2

    def __init__(self, row, col, color):
        self.row = row
        self.col = col
        self.color = color
        self.king = False
        self.calc_pos()

    def calc_pos(self):
        self.x = self.col * SQUARE_SIZE + SQUARE_SIZE // 2
        self.y = self.row * SQUARE_SIZE + SQUARE_SIZE // 2 + TOP_OFFSET

    def make_king(self):
        self.king = True

    def draw(self, win):
        radius = SQUARE_SIZE // 2 - self.PADDING
        pygame.draw.circle(win, GRAY, (self.x, self.y), radius + self.OUTLINE)
        pygame.draw.circle(win, self.color, (self.x, self.y), radius)
        if self.king:
            pygame.draw.circle(win, GREEN, (self.x, self.y), radius//2)

    def move(self, row, col):
        self.row = row
        self.col = col
        self.calc_pos()

# ---------------- FUNÇÕES DE JOGO ----------------
def create_pieces():
    ps = []
    for row in range(3):
        for col in range(COLS):
            if (row + col) % 2 == 1:
                ps.append(Piece(row, col, BLACK))
    for row in range(5, ROWS):
        for col in range(COLS):
            if (row + col) % 2 == 1:
                ps.append(Piece(row, col, RED))
    return ps

def draw_board(win, valid_moves=None):
    win.fill(GRAY)
    # banner pequeno
    pygame.draw.rect(win, GRAY, (WIDTH//2-100, 10, 200, 30))
    text1 = font.render("HackCHECK", True, BLUE)
    text2 = font.render(" V.1 Beta", True, WHITE)
    win.blit(text1, (WIDTH//2-90, 15))
    win.blit(text2, (WIDTH//2 + 10, 15))
    # tabuleiro
    for row in range(ROWS):
        for col in range(COLS):
            color = WHITE if (row + col) % 2 == 0 else BLACK
            pygame.draw.rect(win, color, (col*SQUARE_SIZE, row*SQUARE_SIZE+TOP_OFFSET, SQUARE_SIZE, SQUARE_SIZE))
    # mostra movimentos válidos
    if valid_moves:
        for r,c in valid_moves:
            pygame.draw.rect(win, YELLOW, (c*SQUARE_SIZE, r*SQUARE_SIZE+TOP_OFFSET, SQUARE_SIZE, SQUARE_SIZE), 5)

def get_piece(row, col):
    for p in pieces:
        if p.row == row and p.col == col:
            return p
    return None

def get_valid_moves(piece):
    moves = {}
    if hack_active["F3"] or piece.king:  # livre ou rei
        for r in range(ROWS):
            for c in range(COLS):
                if not get_piece(r, c):
                    moves[(r, c)] = []
    else:
        directions = [(-1, -1), (-1, 1)] if piece.color == RED else [(1, -1), (1, 1)]
        if piece.king:
            directions += [(-d[0], -d[1]) for d in directions]
        for dr, dc in directions:
            r, c = piece.row + dr, piece.col + dc
            if 0 <= r < ROWS and 0 <= c < COLS:
                if not get_piece(r, c):
                    moves[(r, c)] = []
                elif get_piece(r, c).color != piece.color:
                    jump_r, jump_c = r + dr, c + dc
                    if 0 <= jump_r < ROWS and 0 <= jump_c < COLS and not get_piece(jump_r, jump_c):
                        moves[(jump_r, jump_c)] = [(r, c)]
    return moves

def remove(pieces_to_remove):
    global pieces
    pieces = [p for p in pieces if (p.row, p.col) not in pieces_to_remove]

def winner():
    reds = [p for p in pieces if p.color == RED]
    blacks = [p for p in pieces if p.color == BLACK]
    if not reds:
        return "BOT venceu!"
    if not blacks:
        return "Você venceu!"
    return None

# ---------------- HACKS ----------------
def add_message(msg):
    messages.append(font_small.render(msg, True, BLUE))

def apply_hacks():
    global f5_running
    if hack_active["F1"]:
        enemies = [p for p in pieces if p.color == BLACK]
        if enemies:
            victim = random.choice(enemies)
            pieces.remove(victim)
            add_message("F1: Você removeu 1 peça do adversário")
        hack_active["F1"] = False
    if hack_active["F2"]:
        for p in pieces:
            if p.color == RED:
                p.make_king()
        add_message("F2: Você virou Rei")
        hack_active["F2"] = False
    if hack_active["F3"]:
        for p in pieces:
            if p.color == RED:
                p.king = True
        add_message("F3: Todas as suas peças estão livres!")
        hack_active["F3"] = False
    if hack_active["F4"]:
        for p in list(pieces):
            if p.color == BLACK:
                pieces.remove(p)
        add_message("F4: Você ganhou instantaneamente!")
        hack_active["F4"] = False
    if hack_active["F5"]:
        f5_running = not f5_running
        hack_active["F5"] = False

def draw_messages(win):
    y = HEIGHT - 30
    for msg in messages[-3:]:
        win.blit(msg, (10, y))
        y -= 20
    if f5_running:
        print("Hackeado pelo gpt... Os créditos são dele kkkk")

# ---------------- BOT ----------------
def bot_move():
    time.sleep(1)
    moves_list = []
    for p in pieces:
        if p.color == BLACK:
            moves = get_valid_moves(p)
            for move, captured in moves.items():
                moves_list.append((p, move, captured))
    if not moves_list:
        return

    # Define estratégia por dificuldade
    if bot_level == 1:  # Fácil: aleatório
        capture_moves = [m for m in moves_list if m[2]]
        if capture_moves:
            p, move, captured = random.choice(capture_moves)
        else:
            p, move, captured = random.choice(moves_list)
    elif bot_level == 2:  # Médio: prioriza captura
        capture_moves = [m for m in moves_list if m[2]]
        if capture_moves:
            p, move, captured = max(capture_moves, key=lambda x: len(x[2]))
        else:
            p, move, captured = random.choice(moves_list)
    else:  # Difícil: captura máxima e proteção
        capture_moves = [m for m in moves_list if m[2]]
        if capture_moves:
            # Prioriza capturar mais peças e proteger o rei
            p, move, captured = max(capture_moves, key=lambda x: len(x[2]) + (2 if x[0].king else 0))
        else:
            # Evita mover para casa vulnerável
            safe_moves = []
            for m in moves_list:
                r, c = m[1]
                vulnerable = False
                for dr, dc in [(-1,-1),(-1,1),(1,-1),(1,1)]:
                    nr, nc = r+dr, c+dc
                    enemy = get_piece(nr, nc)
                    if enemy and enemy.color == RED:
                        vulnerable = True
                        break
                if not vulnerable:
                    safe_moves.append(m)
            if safe_moves:
                p, move, captured = random.choice(safe_moves)
            else:
                p, move, captured = random.choice(moves_list)

    p.move(move[0], move[1])
    remove(captured)
    # captura múltipla obrigatória
    while True:
        valid = get_valid_moves(p)
        capture_next = {mv:cap for mv,cap in valid.items() if cap}
        if capture_next:
            mv, cap = random.choice(list(capture_next.items()))
            p.move(mv[0], mv[1])
            remove(cap)
        else:
            break
    if (p.color == BLACK and p.row == ROWS-1) or (p.color == RED and p.row == 0):
        p.make_king()

# ---------------- TELAS INTERATIVAS ----------------
def tela_inicial():
    selecting = True
    while selecting:
        win.fill(GRAY)
        txt = font_big.render("Escolha a dificuldade: 1-Fácil 2-Médio 3-Difícil", True, BLUE)
        win.blit(txt, (WIDTH//2 - txt.get_width()//2, HEIGHT//2 - 50))
        pygame.display.update()
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                pygame.quit()
                sys.exit()
            if event.type == pygame.KEYDOWN:
                global bot_level
                if event.key == pygame.K_1:
                    bot_level = 1
                    selecting = False
                elif event.key == pygame.K_2:
                    bot_level = 2
                    selecting = False
                elif event.key == pygame.K_3:
                    bot_level = 3
                    selecting = False

def tela_final(msg):
    showing = True
    while showing:
        win.fill(GRAY)
        txt = font_big.render(msg, True, RED if "Você" in msg else BLACK)
        win.blit(txt, (WIDTH//2 - txt.get_width()//2, HEIGHT//2 - 50))
        txt2 = font.render("Pressione ESC para sair", True, WHITE)
        win.blit(txt2, (WIDTH//2 - txt2.get_width()//2, HEIGHT//2 + 20))
        pygame.display.update()
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                pygame.quit()
                sys.exit()
            if event.type == pygame.KEYDOWN:
                if event.key == pygame.K_ESCAPE:
                    showing = False

# ---------------- MAIN ----------------
def main():
    global pieces, turn
    tela_inicial()
    pieces = create_pieces()
    run = True
    clock = pygame.time.Clock()
    selected = None

    while run:
        clock.tick(60)
        draw_board(win, get_valid_moves(selected) if selected else None)
        for p in pieces:
            p.draw(win)
        draw_messages(win)
        pygame.display.update()

        w = winner()
        if w:
            tela_final(w)
            run = False

        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                run = False
            if event.type == pygame.KEYDOWN:
                if event.key == pygame.K_F1: hack_active["F1"] = True
                if event.key == pygame.K_F2: hack_active["F2"] = True
                if event.key == pygame.K_F3: hack_active["F3"] = True
                if event.key == pygame.K_F4: hack_active["F4"] = True
                if event.key == pygame.K_F5: hack_active["F5"] = True

            if turn == "player" and event.type == pygame.MOUSEBUTTONDOWN:
                x, y = pygame.mouse.get_pos()
                row = (y - TOP_OFFSET) // SQUARE_SIZE
                col = x // SQUARE_SIZE
                if selected:
                    valid_moves = get_valid_moves(selected)
                    if (row, col) in valid_moves:
                        selected.move(row, col)
                        remove(valid_moves[(row, col)])
                        if selected.color == RED and selected.row == 0:
                            selected.make_king()
                        selected = None
                        turn = "bot"
                    else:
                        selected = None
                else:
                    clicked = get_piece(row, col)
                    if clicked and clicked.color == RED:
                        selected = clicked

        apply_hacks()

        if turn == "bot":
            bot_move()
            turn = "player"

    pygame.quit()
    sys.exit()

if __name__ == "__main__":
    main()"

Boa sorte e bom divertimento S2
