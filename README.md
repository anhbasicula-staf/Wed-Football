import pygame
import sys

# Khởi tạo Game
pygame.init()

# Cấu hình màn hình
WIDTH, HEIGHT = 800, 500
screen = pygame.display.set_mode((WIDTH, HEIGHT))
pygame.display.set_caption("FC Online 4 - Mini Version")

# Màu sắc
GREEN = (34, 139, 34)
WHITE = (255, 255, 255)
RED = (200, 0, 0)
BLUE = (0, 0, 255)

# Cầu thủ
player_pos = [100, 250]
player_speed = 5

# Bóng
ball_pos = [400, 250]
ball_speed = [0, 0]
kicked = False

# Vòng lặp game
running = True
clock = pygame.time.Clock()

while running:
    screen.fill(GREEN)
    
    # Vẽ sân vận động (Đường biên, khung thành)
    pygame.draw.rect(screen, WHITE, (0, 0, WIDTH, HEIGHT), 5) # Biên
    pygame.draw.line(screen, WHITE, (WIDTH // 2, 0), (WIDTH // 2, HEIGHT), 5) # Giữa sân
    pygame.draw.rect(screen, WHITE, (WIDTH - 50, 150, 50, 200), 5) # Khung thành
    
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False

    # Điều khiển cầu thủ
    keys = pygame.key.get_pressed()
    if keys[pygame.K_UP] and player_pos[1] > 0:
        player_pos[1] -= player_speed
    if keys[pygame.K_DOWN] and player_pos[1] < HEIGHT - 20:
        player_pos[1] += player_speed
    if keys[pygame.K_LEFT] and player_pos[0] > 0:
        player_pos[0] -= player_speed
    if keys[pygame.K_RIGHT] and player_pos[0] < WIDTH - 20:
        player_pos[0] += player_speed

    # Cơ chế va chạm và sút bóng
    # Nếu cầu thủ chạm bóng
    player_rect = pygame.Rect(player_pos[0], player_pos[1], 20, 20)
    ball_rect = pygame.Rect(ball_pos[0], ball_pos[1], 15, 15)

    if player_rect.colliderect(ball_rect):
        if keys[pygame.K_SPACE]: # Nhấn Space để sút
            ball_speed = [10, 0]
            kicked = True
        else: # Rê bóng
            ball_pos[0] = player_pos[0] + 15
            ball_pos[1] = player_pos[1]

    # Di chuyển bóng sau khi sút
    ball_pos[0] += ball_speed[0]
    
    # Kiểm tra ghi bàn
    if ball_pos[0] > WIDTH - 50 and 150 < ball_pos[1] < 350:
        print("VÀOOOOOOO!")
        ball_pos = [400, 250] # Reset bóng
        ball_speed = [0, 0]

    # Vẽ cầu thủ và bóng
    pygame.draw.circle(screen, BLUE, player_pos, 15) # Cầu thủ
    pygame.draw.circle(screen, WHITE, ball_pos, 10) # Bóng

    pygame.display.flip()
    clock.tick(60)

pygame.quit()
# Danhdz
