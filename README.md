import json
import os
from tkinter import *
from tkinter import ttk, messagebox

class MovieLibrary:
    def __init__(self, root):
        self.root = root
        self.root.title("Movie Library - Личная кинотека")
        self.root.geometry("800x500")
        
        self.movies = []
        self.load_data()
        
        # Поля ввода
        fields_frame = LabelFrame(root, text="Информация о фильме", padx=10, pady=10)
        fields_frame.pack(fill="x", padx=10, pady=5)
        
        Label(fields_frame, text="Название:").grid(row=0, column=0, sticky="w")
        self.title_entry = Entry(fields_frame, width=30)
        self.title_entry.grid(row=0, column=1, padx=5, pady=2)
        
        Label(fields_frame, text="Жанр:").grid(row=0, column=2, sticky="w", padx=(10,0))
        self.genre_entry = Entry(fields_frame, width=20)
        self.genre_entry.grid(row=0, column=3, padx=5, pady=2)
        
        Label(fields_frame, text="Год выпуска:").grid(row=1, column=0, sticky="w", pady=(5,0))
        self.year_entry = Entry(fields_frame, width=10)
        self.year_entry.grid(row=1, column=1, padx=5, pady=(5,0), sticky="w")
        
        Label(fields_frame, text="Рейтинг (0-10):").grid(row=1, column=2, sticky="w", padx=(10,0), pady=(5,0))
        self.rating_entry = Entry(fields_frame, width=10)
        self.rating_entry.grid(row=1, column=3, padx=5, pady=(5,0), sticky="w")
        
        Button(fields_frame, text="➕ Добавить фильм", command=self.add_movie, bg="green", fg="white").grid(row=1, column=4, padx=20, pady=(5,0))
        
        # Фильтры
        filter_frame = LabelFrame(root, text="Фильтрация", padx=10, pady=10)
        filter_frame.pack(fill="x", padx=10, pady=5)
        
        Label(filter_frame, text="Фильтр по жанру:").grid(row=0, column=0, sticky="w")
        self.genre_filter = Entry(filter_frame, width=20)
        self.genre_filter.grid(row=0, column=1, padx=5, pady=2)
        self.genre_filter.bind("<KeyRelease>", self.apply_filters)
        
        Label(filter_frame, text="Фильтр по году:").grid(row=0, column=2, sticky="w", padx=(10,0))
        self.year_filter = Entry(filter_frame, width=10)
        self.year_filter.grid(row=0, column=3, padx=5, pady=2)
        self.year_filter.bind("<KeyRelease>", self.apply_filters)
        
        Button(filter_frame, text="Сбросить фильтры", command=self.reset_filters).grid(row=0, column=4, padx=20)
        
        # Таблица
        table_frame = Frame(root)
        table_frame.pack(fill="both", expand=True, padx=10, pady=5)
        
        scroll_y = Scrollbar(table_frame, orient=VERTICAL)
        self.tree = ttk.Treeview(table_frame, columns=("title", "genre", "year", "rating"), show="headings", yscrollcommand=scroll_y.set)
        scroll_y.config(command=self.tree.yview)
        scroll_y.pack(side=RIGHT, fill=Y)
        self.tree.pack(fill="both", expand=True)
        
        self.tree.heading("title", text="Название")
        self.tree.heading("genre", text="Жанр")
        self.tree.heading("year", text="Год")
        self.tree.heading("rating", text="Рейтинг")
        
        self.tree.column("title", width=250)
        self.tree.column("genre", width=150)
        self.tree.column("year", width=80)
        self.tree.column("rating", width=80)
        
        # Статус бар
        self.status_label = Label(root, text="Готово", bd=1, relief=SUNKEN, anchor=W)
        self.status_label.pack(side=BOTTOM, fill=X)
        
        self.refresh_table()
    
    def validate_year(self, year):
        try:
            y = int(year)
            return 1888 <= y <= 2026  # Год изобретения кино до текущего
        except ValueError:
            return False
    
    def validate_rating(self, rating):
        try:
            r = float(rating)
            return 0 <= r <= 10
        except ValueError:
            return False
    
    def add_movie(self):
        title = self.title_entry.get().strip()
        genre = self.genre_entry.get().strip()
        year = self.year_entry.get().strip()
        rating = self.rating_entry.get().strip()
        
        if not title:
            messagebox.showerror("Ошибка", "Название фильма обязательно!")
            return
        if not genre:
            messagebox.showerror("Ошибка", "Жанр обязателен!")
            return
        if not self.validate_year(year):
            messagebox.showerror("Ошибка", "Год должен быть числом (1888-2026)!")
            return
        if not self.validate_rating(rating):
            messagebox.showerror("Ошибка", "Рейтинг должен быть числом от 0 до 10!")
            return
        
        movie = {
            "title": title,
            "genre": genre,
            "year": int(year),
            "rating": float(rating)
        }
        
        self.movies.append(movie)
        self.save_data()
        self.clear_inputs()
        self.refresh_table()
        self.status_label.config(text=f"Добавлен фильм: {title}")
    
    def clear_inputs(self):
        self.title_entry.delete(0, END)
        self.genre_entry.delete(0, END)
        self.year_entry.delete(0, END)
        self.rating_entry.delete(0, END)
    
    def apply_filters(self, event=None):
        self.refresh_table()
    
    def reset_filters(self):
        self.genre_filter.delete(0, END)
        self.year_filter.delete(0, END)
        self.refresh_table()
    
    def get_filtered_movies(self):
        genre_filter = self.genre_filter.get().strip().lower()
        year_filter = self.year_filter.get().strip()
        
        filtered = self.movies
        
        if genre_filter:
            filtered = [m for m in filtered if genre_filter in m["genre"].lower()]
        
        if year_filter:
            try:
                year_int = int(year_filter)
                filtered = [m for m in filtered if m["year"] == year_int]
            except ValueError:
                pass  # Если год не число, игнорируем фильтр
        
        return filtered
    
    def refresh_table(self):
        for row in self.tree.get_children():
            self.tree.delete(row)
        
        for movie in self.get_filtered_movies():
            self.tree.insert("", END, values=(
                movie["title"],
                movie["genre"],
                movie["year"],
                f"{movie['rating']:.1f}"
            ))
        
        count = len(self.get_filtered_movies())
        self.status_label.config(text=f"Показано фильмов: {count} из {len(self.movies)}")
    
    def save_data(self):
        try:
            with open("movies.json", "w", encoding="utf-8") as f:
                json.dump(self.movies, f, ensure_ascii=False, indent=2)
        except Exception as e:
            messagebox.showerror("Ошибка", f"Не удалось сохранить данные: {e}")
    
    def load_data(self):
        if os.path.exists("movies.json"):
            try:
                with open("movies.json", "r", encoding="utf-8") as f:
                    self.movies = json.load(f)
            except Exception as e:
                messagebox.showerror("Ошибка", f"Не удалось загрузить данные: {e}")
                self.movies = []

if __name__ == "__main__":
    root = Tk()
    app = MovieLibrary(root)
    root.mainloop()
