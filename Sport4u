import pygame
import sys
from pygame.locals import *

# Initialize Pygame
pygame.init()

# Constants
SCREEN_WIDTH = 1200
SCREEN_HEIGHT = 800
WHITE = (255, 255, 255)
LIGHT_BLUE = (173, 216, 230)
GREEN = (144, 238, 144)
BLUE = (100, 149, 237)
DARK_BLUE = (0, 0, 139)
BLACK = (0, 0, 0)
GRAY = (128, 128, 128)
LIGHT_GRAY = (240, 240, 240)

# Screen setup
screen = pygame.display.set_mode((SCREEN_WIDTH, SCREEN_HEIGHT))
pygame.display.set_caption('Sport4u Prototype - Click to Navigate!')
font_large = pygame.font.Font(None, 36)
font_medium = pygame.font.Font(None, 24)
font_small = pygame.font.Font(None, 18)
clock = pygame.time.Clock()

# App States
STATES = {
    'onboarding': 0, 'profile': 1, 'nearby': 2, 'timeline': 3,
    'find_match': 4, 'venues': 5, 'notifications': 6
}
current_state = 'onboarding'

# Sample Data (from your mockup)
user_profile = {'name': 'Jane Doe', 'age': 28, 'gender': 'Female'}
nearby_players = [
    {'name': 'David Smith', 'skill': 'Casual', 'avatar': '👨'},
    {'name': 'Sarah Johnson', 'skill': 'Advanced', 'avatar': '👩'},
    {'name': 'Michael Brown', 'skill': 'Casual', 'avatar': '🧔'},
    {'name': 'Emma Wilson', 'skill': 'Advanced', 'avatar': '👩‍🦰'}
]
timeline_posts = [
    {'user': 'Sarah Johnson', 'text': 'Anyone up for a match today? 🎾', 'likes': 24, 'comments': 3},
    {'user': 'Emily Zhao', 'text': 'Tennis vibes! #Sport4u', 'likes': 12, 'comments': 1}
]
chat_preview = [
    {'user': 'Emma Wilson', 'message': '#Emma Are you up for a match today?', 'reply': 'Sure! What time? Tomorrow at 5pm? Sounds good!'}
]
notifications = [
    'David Smith invited you to a match 🏃',
    'Sarah Johnson is now following you 👋',
    'Emma Wilson invited you to an event 📅'
]
venues = [
    {'name': 'The Park Tennis Courts', 'distance': '10 min 🕒', 'map_pin': '📍'},
    {'name': 'Brighton Sports Club', 'distance': '15 min 🕒', 'map_pin': '📍'}
]

# Button class for interactivity
class Button:
    def __init__(self, x, y, w, h, text, color=BLUE, text_color=WHITE):
        self.rect = pygame.Rect(x, y, w, h)
        self.text = text
        self.color = color
        self.text_color = text_color

    def draw(self, screen):
        pygame.draw.rect(screen, self.color, self.rect, border_radius=10)
        text_surf = font_medium.render(self.text, True, self.text_color)
        text_rect = text_surf.get_rect(center=self.rect.center)
        screen.blit(text_surf, text_rect)

    def is_clicked(self, pos):
        return self.rect.collidepoint(pos)

# Draw functions for each screen
def draw_onboarding():
    screen.fill(LIGHT_BLUE)
    title = font_large.render('SPORT4U', True, DARK_BLUE)
    screen.blit(title, (100, 100))
    
    # Simple runner illustration
    pygame.draw.circle(screen, GREEN, (150, 300), 30)  # Head
    pygame.draw.rect(screen, GREEN, (120, 330, 60, 100))  # Body
    pygame.draw.line(screen, GREEN, (180, 330), (220, 280), 5)  # Arm
    pygame.draw.line(screen, GREEN, (120, 430), (80, 480), 5)  # Leg
    
    signin_btn = Button(100, 450, 120, 50, 'Sign In')
    register_btn = Button(100, 520, 120, 50, 'Register', GREEN)
    signin_btn.draw(screen)
    register_btn.draw(screen)
    return [signin_btn, register_btn]  # Return buttons for click handling

def draw_profile():
    screen.fill(WHITE)
    title = font_medium.render('Set Up Profile', True, BLACK)
    screen.blit(title, (100, 80))
    
    # Profile fields (static for sim; click to "edit")
    y = 150
    fields = [
        ('Name:', user_profile['name']),
        ('Age:', str(user_profile['age'])),
        ('Gender:', user_profile['gender'])
    ]
    for label, value in fields:
        pygame.draw.rect(screen, LIGHT_GRAY, (100, y, 400, 40), border_radius=5)
        label_surf = font_small.render(label, True, BLACK)
        value_surf = font_small.render(value, True, GRAY)
        screen.blit(label_surf, (110, y + 10))
        screen.blit(value_surf, (250, y + 10))
        y += 60
    
    next_btn = Button(100, 350, 120, 50, 'Next', GREEN)
    next_btn.draw(screen)
    return [next_btn]

def draw_nearby():
    screen.fill(WHITE)
    title = font_medium.render('Nearby Players', True, BLACK)
    screen.blit(title, (100, 80))
    
    # Search bar
    pygame.draw.rect(screen, LIGHT_BLUE, (500, 80, 200, 40), border_radius=20)
    search_icon = font_small.render('🔍 Search', True, GRAY)
    screen.blit(search_icon, (520, 90))
    
    y = 150
    for player in nearby_players[:4]:  # Show 4
        # Avatar placeholder
        pygame.draw.circle(screen, BLUE, (110, y + 20), 25)
        screen.blit(font_small.render(player['avatar'], True, WHITE), (105, y + 15))
        
        name_surf = font_small.render(player['name'], True, BLACK)
        skill_surf = font_small.render(player['skill'], True, GRAY)
        screen.blit(name_surf, (150, y))
        screen.blit(skill_surf, (150, y + 25))
        
        # Chat/Add buttons (sim)
        chat_btn = Button(450, y, 80, 30, 'Chat', BLUE)
        add_btn = Button(540, y, 80, 30, 'Add', GREEN)
        chat_btn.draw(screen)
        add_btn.draw(screen)
        y += 80
    return []  # No main buttons

def draw_timeline():
    screen.fill(WHITE)
    title = font_medium.render('Timeline', True, BLACK)
    screen.blit(title, (100, 80))
    
    # Map snippet (simple green area)
    pygame.draw.rect(screen, GREEN, (100, 120, 200, 150))
    pin = font_large.render('📍', True, RED)  # RED not defined, use DARK_BLUE
    screen.blit(pin, (180, 140))
    
    y = 300
    for post in timeline_posts:
        # User avatar
        pygame.draw.circle(screen, BLUE, (110, y + 10), 20)
        user_surf = font_small.render(post['user'][:10] + '...', True, BLACK)  # Shorten
        screen.blit(user_surf, (140, y))
        
        text_surf = font_small.render(post['text'], True, BLACK)
        screen.blit(text_surf, (140, y + 25))
        
        likes = font_small.render(f'❤️ {post["likes"]} 💬 {post["comments"]}', True, GRAY)
        screen.blit(likes, (140, y + 45))
        y += 100
    
    # Chat preview card
    pygame.draw.rect(screen, LIGHT_GRAY, (450, 300, 300, 150), border_radius=10)
    chat_title = font_small.render('Emma Wilson', True, BLACK)
    screen.blit(chat_title, (460, 310))
    for msg in chat_preview[0]['message'].split('?')[0:2]:  # Truncate
        msg_surf = font_small.render(msg + '?', True, DARK_BLUE)
        screen.blit(msg_surf, (460, 340))
    return []

def draw_find_match():
    screen.fill(WHITE)
    title = font_medium.render('Find Your Match', True, BLACK)
    screen.blit(title, (100, 80))
    
    # Filters
    y = 150
    filters = [
        'Sport: Tennis ▼',
        'Play/Watch: One ▼',
        'Age range: 18 ───●── 35'
    ]
    for f in filters:
        pygame.draw.rect(screen, LIGHT_GRAY, (100, y, 300, 40), border_radius=5)
        filter_surf = font_small.render(f, True, GRAY)
        screen.blit(filter_surf, (110, y + 10))
        y += 60
    
    search_btn = Button(100, 300, 120, 50, 'Search', GREEN)
    search_btn.draw(screen)
    return [search_btn]

def draw_venues():
    screen.fill(WHITE)
    title = font_medium.render('Venues', True, BLACK)
    screen.blit(title, (100, 80))
    
    # Simple map
    pygame.draw.rect(screen, GREEN, (450, 120, 300, 200))
    for i, venue in enumerate(venues):
        pin_x = 500 + i * 100
        pin = font_medium.render(venue['map_pin'], True, RED if 'RED' in locals() else DARK_BLUE)
        screen.blit(pin, (pin_x, 150 + i * 80))
    
    y = 350
    for venue in venues:
        name_surf = font_small.render(venue['name'], True, BLACK)
        dist_surf = font_small.render(venue['distance'], True, GRAY)
        screen.blit(name_surf, (110, y))
        screen.blit(dist_surf, (110, y + 20))
        book_btn = Button(450, y, 80, 30, 'Book', GREEN)
        book_btn.draw(screen)
        y += 80
    return []  # Buttons per venue, but sim

def draw_notifications():
    screen.fill(WHITE)
    title = font_medium.render('Notifications', True, BLACK)
    screen.blit(title, (100, 80))
    
    y = 150
    for notif in notifications:
        pygame.draw.rect(screen, LIGHT_GRAY, (100, y, 500, 40), border_radius=5)
        notif_surf = font_small.render(notif, True, BLACK)
        screen.blit(notif_surf, (110, y + 10))
        y += 50
    return []

# Main loop
running = True
buttons = []
while running:
    for event in pygame.event.get():
        if event.type == QUIT or (event.type == KEYDOWN and event.key == K_ESCAPE):
            running = False
        elif event.type == MOUSEBUTTONDOWN:
            pos = pygame.mouse.get_pos()
            clicked_buttons = [b for b in buttons if b.is_clicked(pos)]
            if clicked_buttons:
                # Simulate navigation on click
                state_order = ['onboarding', 'profile', 'nearby', 'timeline', 'find_match', 'venues', 'notifications']
                idx = state_order.index(current_state)
                current_state = state_order[(idx + 1) % len(state_order)]
            # For onboarding buttons
            if current_state == 'onboarding' and buttons:
                if buttons[1].is_clicked(pos):  # Register
                    current_state = 'profile'
    
    # Clear screen
    screen.fill(WHITE)
    
    # Draw current screen and get buttons
    if current_state == 'onboarding':
        buttons = draw_onboarding()
    elif current_state == 'profile':
        buttons = draw_profile()
    elif current_state == 'nearby':
        buttons = draw_nearby()
    elif current_state == 'timeline':
        buttons = draw_timeline()
    elif current_state == 'find_match':
        buttons = draw_find_match()
    elif current_state == 'venues':
        buttons = draw_venues()
    elif current_state == 'notifications':
        buttons = draw_notifications()
    
    # Instructions
    instr = font_small.render('Click buttons to navigate | ESC to quit | Inspired by your mockups!', True, GRAY)
    screen.blit(instr, (50, SCREEN_HEIGHT - 30))
    
    pygame.display.flip()
    clock.tick(60)

pygame.quit()
sys.exit()
