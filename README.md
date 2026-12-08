# Final-Project
import pygame
import random
import sys

# ---------- SETTINGS ----------
CELL = 20                      # size of one square on the grid
COLS = 30                      # number of columns
ROWS = 24                      # number of rows
SCORE_BAR = 40                 # space at the top for the score
WIDTH = COLS * CELL
HEIGHT = ROWS * CELL + SCORE_BAR

START_SPEED = 8                # frames per second at the start
MAX_SPEED = 20                 # the game won't go faster than this
OBSTACLES_AT_START = 5         # obstacles when the game begins
FOOD_PER_OBSTACLE = 3          # add an obstacle every 3 foods

# Colors (R, G, B)
BLACK = (0, 0, 0)
WHITE = (255, 255, 255)
GREEN = (50, 205, 50)
DARK_GREEN = (30, 140, 30)
RED = (220, 40, 40)
GRAY = (120, 120, 120)
DARK_GRAY = (70, 70, 70)
BG_COLOR = (25, 25, 35)
GRID_COLOR = (35, 35, 48)
YELLOW = (255, 215, 0)

# Directions are stored as (change in x, change in y)
UP = (0, -1)
DOWN = (0, 1)
LEFT = (-1, 0)
RIGHT = (1, 0)


# ---------- HELPER FUNCTIONS ----------

def random_empty_cell(snake, obstacles, food=None):
    """Find a random grid square that nothing is sitting on."""
    while True:
        x = random.randint(0, COLS - 1)
        y = random.randint(0, ROWS - 1)
        spot = (x, y)
        if spot not in snake and spot not in obstacles and spot != food:
            return spot


def make_obstacle(snake, obstacles, food):
    """Pick a spot for a new obstacle. It can't be too close to the snake's head,
    otherwise the player wouldn't have time to react."""
    head_x, head_y = snake[0]
    while True:
        spot = random_empty_cell(snake, obstacles, food)
        distance = abs(spot[0] - head_x) + abs(spot[1] - head_y)
        if distance > 5:
            return spot


def reset_game():
    """Set up a brand new game and return all the starting values."""
    snake = [(COLS // 2, ROWS // 2),
             (COLS // 2 - 1, ROWS // 2),
             (COLS // 2 - 2, ROWS // 2)]
    direction = RIGHT
    obstacles = []
    food = random_empty_cell(snake, obstacles)

    # keep the obstacles away from the snake's starting row so you don't die instantly
    while len(obstacles) < OBSTACLES_AT_START:
        spot = make_obstacle(snake, obstacles, food)
        if abs(spot[1] - snake[0][1]) > 1:
            obstacles.append(spot)

    score = 0
    foods_eaten = 0
    return snake, direction, obstacles, food, score, foods_eaten


def draw_text(screen, text, size, color, center_x, center_y):
    """Draw text in the middle of a point on the screen."""
    font = pygame.font.SysFont("arial", size, bold=True)
    image = font.render(text, True, color)
    rect = image.get_rect(center=(center_x, center_y))
    screen.blit(image, rect)


def draw_grid(screen):
    """Draw faint grid lines so it looks like a board."""
    for x in range(0, WIDTH, CELL):
        pygame.draw.line(screen, GRID_COLOR, (x, SCORE_BAR), (x, HEIGHT))
    for y in range(SCORE_BAR, HEIGHT, CELL):
        pygame.draw.line(screen, GRID_COLOR, (0, y), (WIDTH, y))


def draw_cell(screen, spot, color, border_color=None):
    """Draw one square of the board (used for snake, food, and obstacles)."""
    x = spot[0] * CELL
    y = spot[1] * CELL + SCORE_BAR
    pygame.draw.rect(screen, color, (x + 1, y + 1, CELL - 2, CELL - 2))
    if border_color:
        pygame.draw.rect(screen, border_color, (x + 1, y + 1, CELL - 2, CELL - 2), 2)


def draw_game(screen, snake, obstacles, food, score, high_score):
    """Draw everything for one frame of the game."""
    screen.fill(BG_COLOR)
    draw_grid(screen)

    # obstacles
    for spot in obstacles:
        draw_cell(screen, spot, GRAY, DARK_GRAY)

    # food
    draw_cell(screen, food, RED)

    # snake (head is a different color so you can tell where it's going)
    for i, part in enumerate(snake):
        if i == 0:
            draw_cell(screen, part, YELLOW, DARK_GREEN)
        else:
            draw_cell(screen, part, GREEN, DARK_GREEN)

    # score bar at the top
    pygame.draw.rect(screen, BLACK, (0, 0, WIDTH, SCORE_BAR))
    font = pygame.font.SysFont("arial", 22, bold=True)
    score_image = font.render("Score: " + str(score), True, WHITE)
    best_image = font.render("Best: " + str(high_score), True, YELLOW)
    screen.blit(score_image, (10, 8))
    screen.blit(best_image, (WIDTH - best_image.get_width() - 10, 8))


def draw_start_screen(screen):
    screen.fill(BG_COLOR)
    draw_text(screen, "SNAKE", 72, GREEN, WIDTH // 2, 150)
    draw_text(screen, "with Obstacles!", 32, WHITE, WIDTH // 2, 210)
    draw_text(screen, "Arrow keys or WASD to move", 20, WHITE, WIDTH // 2, 300)
    draw_text(screen, "Eat the red food. Avoid the gray blocks!", 20, WHITE, WIDTH // 2, 330)
    draw_text(screen, "More obstacles appear as you eat", 20, WHITE, WIDTH // 2, 360)
    draw_text(screen, "Press SPACE to start", 28, YELLOW, WIDTH // 2, 430)


def draw_game_over(screen, score, high_score, reason):
    # dark see-through box over the game
    overlay = pygame.Surface((WIDTH, HEIGHT))
    overlay.set_alpha(190)
    overlay.fill(BLACK)
    screen.blit(overlay, (0, 0))

    draw_text(screen, "GAME OVER", 60, RED, WIDTH // 2, 170)
    draw_text(screen, reason, 22, WHITE, WIDTH // 2, 230)
    draw_text(screen, "Final Score: " + str(score), 32, WHITE, WIDTH // 2, 290)
    if score >= high_score and score > 0:
        draw_text(screen, "NEW HIGH SCORE!", 28, YELLOW, WIDTH // 2, 340)
    else:
        draw_text(screen, "Best: " + str(high_score), 24, YELLOW, WIDTH // 2, 340)
    draw_text(screen, "Press SPACE to play again", 24, GREEN, WIDTH // 2, 410)
    draw_text(screen, "Press ESC to quit", 20, WHITE, WIDTH // 2, 445)


# ---------- MAIN GAME ----------

def main():
    pygame.init()
    screen = pygame.display.set_mode((WIDTH, HEIGHT))
    pygame.display.set_caption("Snake with Obstacles")
    clock = pygame.time.Clock()

    snake, direction, obstacles, food, score, foods_eaten = reset_game()
    high_score = 0
    next_direction = direction   # remembers the key press until the next move
    state = "start"              # can be "start", "playing", or "game over"
    reason = ""

    running = True
    while running:

        # ----- 1. Handle key presses -----
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                running = False

            if event.type == pygame.KEYDOWN:
                if event.key == pygame.K_ESCAPE:
                    running = False

                if state == "start" or state == "game over":
                    if event.key == pygame.K_SPACE:
                        snake, direction, obstacles, food, score, foods_eaten = reset_game()
                        next_direction = direction
                        state = "playing"

                elif state == "playing":
                    # The snake can't turn straight back into itself,
                    # so we check that the new direction isn't the opposite one.
                    if event.key in (pygame.K_UP, pygame.K_w) and direction != DOWN:
                        next_direction = UP
                    elif event.key in (pygame.K_DOWN, pygame.K_s) and direction != UP:
                        next_direction = DOWN
                    elif event.key in (pygame.K_LEFT, pygame.K_a) and direction != RIGHT:
                        next_direction = LEFT
                    elif event.key in (pygame.K_RIGHT, pygame.K_d) and direction != LEFT:
                        next_direction = RIGHT

        # ----- 2. Update the game -----
        if state == "playing":
            direction = next_direction

            # figure out where the head will be
            head_x, head_y = snake[0]
            new_head = (head_x + direction[0], head_y + direction[1])

            # did we crash?
            if new_head[0] < 0 or new_head[0] >= COLS or new_head[1] < 0 or new_head[1] >= ROWS:
                reason = "You hit the wall!"
                state = "game over"
            elif new_head in obstacles:
                reason = "You hit an obstacle!"
                state = "game over"
            elif new_head in snake:
                reason = "You ran into yourself!"
                state = "game over"
            else:
                # safe to move: add the new head at the front
                snake.insert(0, new_head)

                if new_head == food:
                    # ate the food: snake grows (we don't remove the tail)
                    score += 10
                    foods_eaten += 1
                    food = random_empty_cell(snake, obstacles)

                    # every few foods, add another obstacle
                    if foods_eaten % FOOD_PER_OBSTACLE == 0:
                        obstacles.append(make_obstacle(snake, obstacles, food))
                else:
                    # didn't eat: remove the tail so the snake stays the same length
                    snake.pop()

            if score > high_score:
                high_score = score

        # ----- 3. Draw everything -----
        if state == "start":
            draw_start_screen(screen)
        else:
            draw_game(screen, snake, obstacles, food, score, high_score)
            if state == "game over":
                draw_game_over(screen, score, high_score, reason)

        pygame.display.flip()

        # the snake gets faster as your score goes up
        speed = min(START_SPEED + score // 50, MAX_SPEED)
        clock.tick(speed)

    pygame.quit()
    sys.exit()


# This makes sure the game only runs when we run this file directly
if __name__ == "__main__":
    main()
