import json
import os
from telegram import Update, InlineKeyboardButton, InlineKeyboardMarkup
from telegram.ext import ApplicationBuilder, CommandHandler, CallbackQueryHandler, ContextTypes

TOKEN = "7884961487:AAHb4VdO5TMhEPAm_NA_kt5yRk1FN7VoTeI"
DATA_FILE = "user_data.json"

# Load/save subscriber data
def load_data():
    if os.path.exists(DATA_FILE):
        with open(DATA_FILE, "r") as f:
            return json.load(f)
    return {}

def save_data(data):
    with open(DATA_FILE, "w") as f:
        json.dump(data, f)

# Chapters/Skills per subject
chapters = {
    "freshman_math": ["Chapter 1", "Chapter 2", "Chapter 3", "Chapter 4"],
    "freshman_physics": ["Chapter 1", "Chapter 2", "Chapter 3", "Chapter 4",
                         "Chapter 5", "Chapter 6", "Chapter 7", "Chapter 8"],
    "freshman_psychology": ["Chapter 1", "Chapter 2", "Chapter 3", "Chapter 4", "Chapter 5", "Chapter 6"],
    "freshman_logic": ["Chapter 1", "Chapter 2", "Chapter 3", "Chapter 4", "Chapter 5"],
    "freshman_english": ["Skill 1", "Skill 2"],
    "freshman_geo": ["Chapter 1", "Chapter 2", "Chapter 3", "Chapter 4",
                     "Chapter 5", "Chapter 6", "Chapter 7", "Chapter 8"]
}

# Show first page only once per user
first_page_shown = set()

# Start command
async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_id = update.message.from_user.id
    if user_id not in first_page_shown:
        first_page_shown.add(user_id)
        text = (
            "What can this bot do?\n\n"
            "Abfastbot Barattootaaf, Kitaabotaa fi Gaaffiiwwan shaakalaa kan dhiyeessudha.\n"
            "Kitaaba barattootaa Kutaa 8ffaa, 9ffaa, 10ffaa, 11ffaa, 12ffaa, fi Qormaata kutaa 8ffaa kan naannoo oromiyaa,\n"
            "Qormaata biyyooleessaa kutaa 12ffaa fi Gaaffiiwwa barattoota Haaraa university seenanii kan of keessatti qabatudha.\n\n"
            "Qalamaan biyya haa jijjiirru\n\n"
            "**Navigation Tip:**\n"
            "Use Control + Shift + M to toggle the tab key moving focus.\n"
            "Alternatively, press Esc then Tab to move to the next interactive element on the page."
        )
        await update.message.reply_text(text)

    # Show menu & contact
    keyboard = [
        [InlineKeyboardButton("📋 Menu", callback_data="menu")],
        [InlineKeyboardButton("📞 Contact", url="https://t.me/YourContactLink")]
    ]
    await update.message.reply_text(
        "Choose an option:",
        reply_markup=InlineKeyboardMarkup(keyboard)
    )

# Main menu
async def menu(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.callback_query
    await query.answer()
    keyboard = [
        [InlineKeyboardButton("Grade 12 Examination", callback_data="twelfth")],
        [InlineKeyboardButton("Grade 8 Examination", callback_data="eighth")],
        [InlineKeyboardButton("Freshman", callback_data="freshman")],
        [InlineKeyboardButton("⬅ Go Back", callback_data="start")]
    ]
    await query.edit_message_text("Choose your grade level:", reply_markup=InlineKeyboardMarkup(keyboard))

# Handle grade and subject selections
async def grade_buttons(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.callback_query
    await query.answer()
    data = query.data
    user_id = str(query.from_user.id)

    data_dict = load_data()
    if user_id not in data_dict:
        data_dict[user_id] = {}
        save_data(data_dict)

    # Freshman subjects
    if data == "freshman":
        keyboard = [
            [InlineKeyboardButton("Mathematics", callback_data="freshman_math")],
            [InlineKeyboardButton("Physics", callback_data="freshman_physics")],
            [InlineKeyboardButton("Psychology", callback_data="freshman_psychology")],
            [InlineKeyboardButton("Logic & Critical Thinking", callback_data="freshman_logic")],
            [InlineKeyboardButton("English", callback_data="freshman_english")],
            [InlineKeyboardButton("Geography", callback_data="freshman_geo")],
            [InlineKeyboardButton("⬅ Go Back", callback_data="menu")]
        ]
        await query.edit_message_text("Freshman Subjects:", reply_markup=InlineKeyboardMarkup(keyboard))

    # Show chapters/skills
    elif data in chapters:
        data_dict[user_id]["current_subject"] = data
        save_data(data_dict)
        keyboard = [[InlineKeyboardButton(ch, callback_data="chapter_back")] for ch in chapters[data]]
        keyboard.append([InlineKeyboardButton("⬅ Go Back", callback_data="freshman")])
        await query.edit_message_text(f"{data.replace('freshman_','').capitalize()} Chapters/Skills:",
                                      reply_markup=InlineKeyboardMarkup(keyboard))

    elif data == "chapter_back":
        query.data = "freshman"
        await grade_buttons(update, context)

    # Grade 12 Examination
    elif data == "twelfth":
        keyboard = [[InlineKeyboardButton(f"{year} Examination", callback_data=f"twelfth_{year}") for year in range(2010, 2018)],
                    [InlineKeyboardButton("⬅ Go Back", callback_data="menu")]]
        await query.edit_message_text("Grade 12 Years:", reply_markup=InlineKeyboardMarkup(keyboard))

    # Grade 8 Examination
    elif data == "eighth":
        keyboard = [
            [InlineKeyboardButton("Mathematics", callback_data="eighth_math")],
            [InlineKeyboardButton("Physics", callback_data="eighth_physics")],
            [InlineKeyboardButton("Biology", callback_data="eighth_bio")],
            [InlineKeyboardButton("Chemistry", callback_data="eighth_chem")],
            [InlineKeyboardButton("⬅ Go Back", callback_data="menu")]
        ]
        await query.edit_message_text("Grade 8 Subjects:", reply_markup=InlineKeyboardMarkup(keyboard))

    elif data == "menu":
        await menu(update, context)
    elif data == "start":
        await start(update, context)
    else:
        await query.edit_message_text(f"You selected: {data}\n\n⬅ Go Back",
                                      reply_markup=InlineKeyboardMarkup([[InlineKeyboardButton("⬅ Go Back", callback_data="menu")]]))

# Application
app = ApplicationBuilder().token(TOKEN).build()
app.add_handler(CommandHandler("start", start))
app.add_handler(CallbackQueryHandler(grade_buttons))

# Run bot
app.run_polling()
