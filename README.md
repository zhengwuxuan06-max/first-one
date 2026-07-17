# first-one
the start
// 2026.7.20 
// 记录1：
// 经典贪吃蛇（Windows 控制台实现）
// 编译：dev C++ (vs code-github对话助手辅助)
// snake.exe snake.c

#include <stdio.h>
#include <stdlib.h>
#include <time.h>
#include <conio.h>
#include <windows.h>

#define WIDTH 40
#define HEIGHT 20
#define MAX_SNAKE 1000

enum Direction { UP, DOWN, LEFT, RIGHT };

int snake_x[MAX_SNAKE];
int snake_y[MAX_SNAKE];
int snake_len;
int food_x, food_y;
enum Direction dir;
int score;
int game_over;

HANDLE hConsole;

void hide_cursor(void)
{
	CONSOLE_CURSOR_INFO info;
	info.dwSize = 100;
	info.bVisible = FALSE;
	SetConsoleCursorInfo(hConsole, &info);
}

void gotoxy(int x, int y)
{
	COORD pos = { (SHORT)x, (SHORT)y };
	SetConsoleCursorPosition(hConsole, pos);
}

void init_game(void)
{
	srand((unsigned)time(NULL));
	snake_len = 5;
	int midx = WIDTH / 2;
	int midy = HEIGHT / 2;
	for (int i = 0; i < snake_len; i++)
	{
		snake_x[i] = midx - i;
		snake_y[i] = midy;
	}
	dir = RIGHT;
	score = 0;
	game_over = 0;
	// place food
	food_x = rand() % (WIDTH - 2) + 1;
	food_y = rand() % (HEIGHT - 2) + 1;
}

int collides_with_snake(int x, int y)
{
	for (int i = 0; i < snake_len; i++)
		if (snake_x[i] == x && snake_y[i] == y)
			return 1;
	return 0;
}

void place_food(void)
{
	do {
		food_x = rand() % (WIDTH - 2) + 1;
		food_y = rand() % (HEIGHT - 2) + 1;
	} while (collides_with_snake(food_x, food_y));
}

void draw(void)
{
	gotoxy(0, 0);
	// top border
	for (int x = 0; x < WIDTH; x++) putchar('#');
	putchar('\n');

	for (int y = 1; y < HEIGHT - 1; y++)
	{
		putchar('#');
		for (int x = 1; x < WIDTH - 1; x++)
		{
			char ch = ' ';
			if (x == food_x && y == food_y) ch = '*';
			else {
				for (int i = 0; i < snake_len; i++)
				{
					if (snake_x[i] == x && snake_y[i] == y)
					{
						ch = (i == 0) ? 'O' : 'o';
						break;
					}
				}
			}
			putchar(ch);
		}
		putchar('#');
		putchar('\n');
	}

	// bottom border
	for (int x = 0; x < WIDTH; x++) putchar('#');
	putchar('\n');

	// score
	printf("Score: %d\n", score);
	fflush(stdout);
}

void update(void)
{
	// read input (non-blocking)
	if (_kbhit())
	{
		int c = _getch();
		// arrow keys return 0 or 0xE0 then the code
		if (c == 0 || c == 0xE0) {
			int code = _getch();
			if (code == 72 && dir != DOWN) dir = UP;       // up
			else if (code == 80 && dir != UP) dir = DOWN;  // down
			else if (code == 75 && dir != RIGHT) dir = LEFT; // left
			else if (code == 77 && dir != LEFT) dir = RIGHT; // right
		} else {
			// WASD controls
			if (c == 'w' || c == 'W') { if (dir != DOWN) dir = UP; }
			else if (c == 's' || c == 'S') { if (dir != UP) dir = DOWN; }
			else if (c == 'a' || c == 'A') { if (dir != RIGHT) dir = LEFT; }
			else if (c == 'd' || c == 'D') { if (dir != LEFT) dir = RIGHT; }
			else if (c == 'q' || c == 'Q') { game_over = 1; }
		}
	}

	// move snake: shift body
	for (int i = snake_len - 1; i > 0; i--)
	{
		snake_x[i] = snake_x[i - 1];
		snake_y[i] = snake_y[i - 1];
	}

	// move head
	if (dir == UP) snake_y[0]--;
	else if (dir == DOWN) snake_y[0]++;
	else if (dir == LEFT) snake_x[0]--;
	else if (dir == RIGHT) snake_x[0]++;

	// check collisions with walls
	if (snake_x[0] <= 0 || snake_x[0] >= WIDTH-1 || snake_y[0] <= 0 || snake_y[0] >= HEIGHT-1)
	{
		game_over = 1;
		return;
	}

	// check collisions with self
	for (int i = 1; i < snake_len; i++)
	{
		if (snake_x[0] == snake_x[i] && snake_y[0] == snake_y[i])
		{
			game_over = 1;
			return;
		}
	}

	// eat food
	if (snake_x[0] == food_x && snake_y[0] == food_y)
	{
		if (snake_len < MAX_SNAKE - 1)
		{
			// extend snake by adding new segment at the tail (copy last)
			snake_x[snake_len] = snake_x[snake_len - 1];
			snake_y[snake_len] = snake_y[snake_len - 1];
			snake_len++;
		}
		score += 10;
		place_food();
	}
}

int main(void)
{
	hConsole = GetStdHandle(STD_OUTPUT_HANDLE);
	hide_cursor();
	init_game();

	// initial clear
	system("cls");

	while (!game_over)
	{
		draw();
		update();
		// speed: decrease sleep as length grows
		int speed = 120 - (snake_len / 5) * 8;
		if (speed < 30) speed = 30;
		Sleep(speed);
	}

	gotoxy(0, HEIGHT + 2);
	printf("Game Over! Final score: %d\n", score);
	printf("按 R 重新开始，任意其他键退出。\n");
	int ch = _getch();
	if (ch == 'r' || ch == 'R') {
		// reset and loop
		system("cls");
		init_game();
		game_over = 0;
		main();
	}

	return 0;
}
