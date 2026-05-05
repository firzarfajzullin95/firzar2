# Итоговая аттестация
# 🌤️ Weather Diary - Дневник погоды

**Автор:** ФайзуллинФирзар

---

## 📖 Описание проекта

**Weather Diary (Дневник погоды)** — это десктопное приложение с графическим интерфейсом на Python для ведения ежедневных записей о погоде. Программа позволяет добавлять, просматривать, фильтровать и удалять записи, а также сохранять их в JSON-файл.

### 🌟 Основные возможности

- ✅ **Добавление записей** — дата, температура, описание погоды, наличие осадков
- 🔍 **Фильтрация по дате** — просмотр записей за конкретный день
- 🌡️ **Фильтрация по температуре** — отображение записей выше +10°C или ниже/равно +10°C
- 📊 **Статистика** — автоматический подсчёт средней, максимальной, минимальной температуры и дней с осадками
- 💾 **Автосохранение** — все записи сохраняются в JSON-файл
- 🗑️ **Удаление записей** — возможность удаления выбранной записи
- 🚫 **Валидация ввода** — проверка формата даты, числового значения температуры, непустого описания
- 📋 **Табличное отображение** — удобный просмотр всех записей

---

## 🔧 Требования к системе

| Компонент | Минимальная версия |
|-----------|-------------------|
| Python | 3.6 или выше |
| Tkinter | Встроен в Python |
| Операционная система | Windows / macOS / Linux |
| Оперативная память | 128 MB |
| Свободное место | 10 MB |

---

## 🚀 Установка и запуск

### Способ 1: Быстрый запуск
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

"""
Weather Diary - Дневник погоды
GUI-приложение для ведения записей о погоде с сохранением в JSON
Автор: Файзуллин Фирзар
Версия: 1.0
"""

import tkinter as tk
from tkinter import ttk, messagebox
import json
import os
from datetime import datetime
from typing import List, Dict, Any


class WeatherDiary:
    """Главный класс приложения Weather Diary"""
    
    def __init__(self, root: tk.Tk):
        """
        Инициализация приложения
        
        Args:
            root: Корневое окно Tkinter
        """
        self.root = root
        self.root.title("Weather Diary - Дневник погоды")
        self.root.geometry("900x650")
        self.root.minsize(800, 550)
        self.root.configure(bg='#e8f4f8')
        
        # Список записей о погоде
        self.entries: List[Dict[str, Any]] = []
        self.data_file: str = "weather_data.json"
        
        # Загрузка существующих данных
        self.load_data()
        
        # Создание интерфейса
        self.create_widgets()
        
        # Обновление отображения
        self.refresh_display()
        
        # Настройка обработки закрытия окна
        self.root.protocol("WM_DELETE_WINDOW", self.on_closing)
    
    def create_widgets(self) -> None:
        """Создание всех GUI-компонентов"""
        
        # Стилизация
        style = ttk.Style()
        style.configure("Title.TLabel", font=("Arial", 16, "bold"))
        style.configure("Header.TLabel", font=("Arial", 12, "bold"))
        
        # ==================== Верхняя панель с заголовком ====================
        title_frame = tk.Frame(self.root, bg='#4a90e2', height=60)
        title_frame.pack(fill="x")
        title_frame.pack_propagate(False)
        
        title_label = tk.Label(
            title_frame, 
            text="🌤️ Дневник погоды", 
            font=("Arial", 20, "bold"),
            fg="white",
            bg='#4a90e2'
        )
        title_label.pack(pady=15)
        
        # ==================== Панель добавления записи ====================
        input_frame = ttk.LabelFrame(self.root, text="Добавить новую запись", padding=15)
        input_frame.pack(fill="x", padx=10, pady=10)
        
        # Дата
        ttk.Label(input_frame, text="Дата:", font=("Arial", 10)).grid(
            row=0, column=0, padx=5, pady=5, sticky="e"
        )
        self.date_entry = ttk.Entry(input_frame, width=20, font=("Arial", 10))
        self.date_entry.grid(row=0, column=1, padx=5, pady=5, sticky="w")
        ttk.Label(input_frame, text="(ГГГГ-ММ-ДД)", foreground="gray").grid(
            row=0, column=2, padx=5, pady=5, sticky="w"
        )
        
        # Температура
        ttk.Label(input_frame, text="Температура (°C):", font=("Arial", 10)).grid(
            row=1, column=0, padx=5, pady=5, sticky="e"
        )
        self.temp_entry = ttk.Entry(input_frame, width=20, font=("Arial", 10))
        self.temp_entry.grid(row=1, column=1, padx=5, pady=5, sticky="w")
        
        # Описание погоды
        ttk.Label(input_frame, text="Описание погоды:", font=("Arial", 10)).grid(
            row=2, column=0, padx=5, pady=5, sticky="e"
        )
        self.desc_entry = ttk.Entry(input_frame, width=40, font=("Arial", 10))
        self.desc_entry.grid(row=2, column=1, columnspan=2, padx=5, pady=5, sticky="w")
        
        # Осадки
        self.precipitation_var = tk.BooleanVar(value=False)
        ttk.Label(input_frame, text="Осадки:", font=("Arial", 10)).grid(
            row=3, column=0, padx=5, pady=5, sticky="e"
        )
        ttk.Checkbutton(
            input_frame, 
            text="Есть осадки", 
            variable=self.precipitation_var,
            onvalue=True,
            offvalue=False
        ).grid(row=3, column=1, padx=5, pady=5, sticky="w")
        
        # Кнопка добавления
        self.add_btn = ttk.Button(
            input_frame, 
            text="➕ Добавить запись", 
            command=self.add_entry,
            width=20
        )
        self.add_btn.grid(row=4, column=0, columnspan=3, pady=15)
        
        # ==================== Панель фильтрации ====================
        filter_frame = ttk.LabelFrame(self.root, text="🔍 Фильтрация записей", padding=10)
        filter_frame.pack(fill="x", padx=10, pady=5)
        
        # Фильтр по дате
        date_filter_frame = ttk.Frame(filter_frame)
        date_filter_frame.pack(fill="x", pady=5)
        
        ttk.Label(date_filter_frame, text="Фильтр по дате:", font=("Arial", 10)).pack(side="left", padx=5)
        self.date_filter_entry = ttk.Entry(date_filter_frame, width=15)
        self.date_filter_entry.pack(side="left", padx=5)
        ttk.Label(date_filter_frame, text="(ГГГГ-ММ-ДД)", foreground="gray").pack(side="left", padx=5)
        ttk.Button(
            date_filter_frame, 
            text="Применить", 
            command=self.filter_by_date,
            width=10
        ).pack(side="left", padx=10)
        ttk.Button(
            date_filter_frame, 
            text="Сбросить", 
            command=self.reset_date_filter,
            width=10
        ).pack(side="left", padx=5)
        
        # Фильтр по температуре
        temp_filter_frame = ttk.Frame(filter_frame)
        temp_filter_frame.pack(fill="x", pady=5)
        
        ttk.Label(temp_filter_frame, text="Фильтр по температуре:", font=("Arial", 10)).pack(side="left", padx=5)
        
        self.temp_filter_var = tk.StringVar(value="all")
        ttk.Radiobutton(
            temp_filter_frame, 
            text="Все", 
            variable=self.temp_filter_var, 
            value="all",
            command=self.filter_by_temperature
        ).pack(side="left", padx=5)
        
        ttk.Radiobutton(
            temp_filter_frame, 
            text="Выше +10°C", 
            variable=self.temp_filter_var, 
            value="above_10",
            command=self.filter_by_temperature
        ).pack(side="left", padx=5)
        
        ttk.Radiobutton(
            temp_filter_frame, 
            text="Ниже или равно +10°C", 
            variable=self.temp_filter_var, 
            value="below_10",
            command=self.filter_by_temperature
        ).pack(side="left", padx=5)
        
        # Индикатор активных фильтров
        self.filter_status_label = ttk.Label(filter_frame, text="", font=("Arial", 9), foreground="blue")
        self.filter_status_label.pack(pady=5)
        
        # ==================== Таблица с записями ====================
        entries_frame = ttk.LabelFrame(self.root, text="📋 Записи о погоде", padding=10)
        entries_frame.pack(fill="both", expand=True, padx=10, pady=10)
        
        # Создание Treeview (таблицы)
        columns = ("date", "temperature", "description", "precipitation")
        self.tree = ttk.Treeview(entries_frame, columns=columns, show="headings", height=12)
        
        # Настройка заголовков
        self.tree.heading("date", text="Дата")
        self.tree.heading("temperature", text="Температура (°C)")
        self.tree.heading("description", text="Описание погоды")
        self.tree.heading("precipitation", text="Осадки")
        
        # Настройка ширины колонок
        self.tree.column("date", width=120)
        self.tree.column("temperature", width=120)
        self.tree.column("description", width=400)
        self.tree.column("precipitation", width=100)
        
        # Добавление скроллбара
        scrollbar = ttk.Scrollbar(entries_frame, orient="vertical", command=self.tree.yview)
        self.tree.configure(yscrollcommand=scrollbar.set)
        
        self.tree.pack(side="left", fill="both", expand=True)
        scrollbar.pack(side="right", fill="y")
        
        # ==================== Нижняя панель с информацией ====================
        bottom_frame = tk.Frame(self.root, bg='#e8f4f8')
        bottom_frame.pack(fill="x", padx=10, pady=5)
        
        self.info_label = tk.Label(
            bottom_frame, 
            text="", 
            font=("Arial", 9), 
            bg='#e8f4f8',
            fg="#666"
        )
        self.info_label.pack(side="left")
        
        self.stats_label = tk.Label(
            bottom_frame, 
            text="", 
            font=("Arial", 9, "bold"), 
            bg='#e8f4f8',
            fg="#4a90e2"
        )
        self.stats_label.pack(side="right")
        
        # Кнопка удаления записи
        delete_btn = ttk.Button(
            bottom_frame, 
            text="🗑 Удалить выбранную запись", 
            command=self.delete_selected_entry,
            width=20
        )
        delete_btn.pack(side="right", padx=10)
        
        self.update_statistics()
    
    def validate_date(self, date_str: str) -> bool:
        """
        Проверка корректности формата даты
        
        Args:
            date_str: Строка с датой
            
        Returns:
            True если дата корректна, иначе False
        """
        try:
            datetime.strptime(date_str, "%Y-%m-%d")
            return True
        except ValueError:
            return False
    
    def add_entry(self) -> None:
        """Добавляет новую запись о погоде с валидацией"""
        
        # Получение данных из полей ввода
        date = self.date_entry.get().strip()
        temperature = self.temp_entry.get().strip()
        description = self.desc_entry.get().strip()
        precipitation = self.precipitation_var.get()
        
        # Валидация даты
        if not date:
            messagebox.showerror("Ошибка валидации", "❌ Поле 'Дата' обязательно для заполнения!")
            self.date_entry.focus_set()
            return
        
        if not self.validate_date(date):
            messagebox.showerror(
                "Ошибка валидации", 
                "❌ Неверный формат даты!\nИспользуйте формат: ГГГГ-ММ-ДД\nПример: 2025-05-15"
            )
            self.date_entry.focus_set()
            return
        
        # Валидация температуры
        if not temperature:
            messagebox.showerror("Ошибка валидации", "❌ Поле 'Температура' обязательно для заполнения!")
            self.temp_entry.focus_set()
            return
        
        try:
            temp_float = float(temperature)
        except ValueError:
            messagebox.showerror(
                "Ошибка валидации", 
                "❌ Температура должна быть числом!\nПримеры: 15, -5, 10.5"
            )
            self.temp_entry.focus_set()
            return
        
        # Валидация описания
        if not description:
            messagebox.showerror("Ошибка валидации", "❌ Поле 'Описание погоды' обязательно для заполнения!")
            self.desc_entry.focus_set()
            return
        
        if len(description) < 3:
            messagebox.showerror("Ошибка валидации", "❌ Описание должно содержать минимум 3 символа!")
            self.desc_entry.focus_set()
            return
        
        # Проверка на дубликат записи за ту же дату
        for entry in self.entries:
            if entry["date"] == date:
                if messagebox.askyesno(
                    "Дубликат даты",
                    f"⚠️ Запись на дату {date} уже существует.\nЗаменить существующую запись?"
                ):
                    # Удаляем старую запись
                    self.entries = [e for e in self.entries if e["date"] != date]
                    break
                else:
                    return
        
        # Создание новой записи
        new_entry = {
            "date": date,
            "temperature": temp_float,
            "description": description,
            "precipitation": "Да" if precipitation else "Нет"
        }
        
        # Добавление записи
        self.entries.append(new_entry)
        
        # Сортировка по дате
        self.entries.sort(key=lambda x: x["date"])
        
        # Сохранение данных
        self.save_data()
        
        # Очистка полей ввода
        self.date_entry.delete(0, tk.END)
        self.temp_entry.delete(0, tk.END)
        self.desc_entry.delete(0, tk.END)
        self.precipitation_var.set(False)
        
        # Обновление отображения
        self.refresh_display()
        self.update_statistics()
        
        messagebox.showinfo("Успех", f"✅ Запись на {date} успешно добавлена!")
    
    def filter_by_date(self) -> None:
        """Фильтрация записей по дате"""
        filter_date = self.date_filter_entry.get().strip()
        
        if not filter_date:
            messagebox.showwarning("Предупреждение", "Введите дату для фильтрации!")
            return
        
        if not self.validate_date(filter_date):
            messagebox.showerror("Ошибка", "Неверный формат даты! Используйте ГГГГ-ММ-ДД")
            return
        
        # Очистка таблицы
        for item in self.tree.get_children():
            self.tree.delete(item)
        
        # Фильтрация и отображение
        filtered = [e for e in self.entries if e["date"] == filter_date]
        
        if filtered:
            for entry in filtered:
                self.tree.insert("", "end", values=(
                    entry["date"],
                    f"{entry['temperature']}°C",
                    entry["description"],
                    entry["precipitation"]
                ))
            self.filter_status_label.config(
                text=f"🔍 Отфильтровано: показаны записи только за {filter_date}",
                foreground="green"
            )
        else:
            self.tree.insert("", "end", values=("Нет записей", "", "", ""))
            self.filter_status_label.config(
                text=f"⚠️ Нет записей за {filter_date}",
                foreground="orange"
            )
        
        self.update_statistics(filtered=filtered)
    
    def reset_date_filter(self) -> None:
        """Сброс фильтра по дате"""
        self.date_filter_entry.delete(0, tk.END)
        self.filter_status_label.config(text="", foreground="blue")
        self.temp_filter_var.set("all")
        self.refresh_display()
    
    def filter_by_temperature(self) -> None:
        """Фильтрация записей по температуре"""
        filter_type = self.temp_filter_var.get()
        
        # Очистка таблицы
        for item in self.tree.get_children():
            self.tree.delete(item)
        
        # Применение фильтра
        if filter_type == "above_10":
            filtered = [e for e in self.entries if e["temperature"] > 10]
            filter_text = "температура выше +10°C"
        elif filter_type == "below_10":
            filtered = [e for e in self.entries if e["temperature"] <= 10]
            filter_text = "температура ниже или равна +10°C"
        else:
            filtered = self.entries
            filter_text = ""
        
        # Отображение записей
        if filtered:
            for entry in filtered:
                self.tree.insert("", "end", values=(
                    entry["date"],
                    f"{entry['temperature']}°C",
                    entry["description"],
                    entry["precipitation"]
                ))
            if filter_text:
                self.filter_status_label.config(
                    text=f"🔍 Отфильтровано: {filter_text}",
                    foreground="green"
                )
        else:
            self.tree.insert("", "end", values=("Нет записей", "", "", ""))
            if filter_text:
                self.filter_status_label.config(
                    text=f"⚠️ Нет записей с {filter_text}",
                    foreground="orange"
                )
        
        self.update_statistics(filtered=filtered if filter_type != "all" else None)
    
    def refresh_display(self) -> None:
        """Обновление отображения всех записей"""
        # Очистка таблицы
        for item in self.tree.get_children():
            self.tree.delete(item)
        
        # Отображение всех записей
        if self.entries:
            for entry in self.entries:
                self.tree.insert("", "end", values=(
                    entry["date"],
                    f"{entry['temperature']}°C",
                    entry["description"],
                    entry["precipitation"]
                ))
            self.filter_status_label.config(text="")
        else:
            self.tree.insert("", "end", values=("Нет записей", "Добавьте первую запись!", "", ""))
            self.filter_status_label.config(text="📭 Дневник пуст. Добавьте первую запись!", foreground="orange")
        
        self.update_statistics()
    
    def delete_selected_entry(self) -> None:
        """Удаление выбранной записи"""
        selected = self.tree.selection()
        
        if not selected:
            messagebox.showwarning("Предупреждение", "Выберите запись для удаления!")
            return
        
        # Получение данных выбранной записи
        item = self.tree.item(selected[0])
        values = item["values"]
        date_to_delete = values[0]
        
        if date_to_delete == "Нет записей":
            return
        
        # Подтверждение удаления
        if messagebox.askyesno(
            "Подтверждение удаления",
            f"⚠️ Вы действительно хотите удалить запись за {date_to_delete}?\nЭто действие нельзя отменить!"
        ):
            # Удаление из списка
            self.entries = [e for e in self.entries if e["date"] != date_to_delete]
            
            # Сохранение и обновление
            self.save_data()
            self.refresh_display()
            
            messagebox.showinfo("Успех", f"✅ Запись за {date_to_delete} удалена!")
    
    def update_statistics(self, filtered: List[Dict[str, Any]] = None) -> None:
        """Обновление статистики"""
        data = filtered if filtered is not None else self.entries
        
        if not data:
            self.stats_label.config(text="📊 Всего записей: 0")
            return
        
        total = len(data)
        
        # Подсчёт дней с осадками
        rainy_days = sum(1 for e in data if e["precipitation"] == "Да")
        
        # Средняя температура
        avg_temp = sum(e["temperature"] for e in data) / total
        
        # Максимальная и минимальная температура
        max_temp = max(e["temperature"] for e in data)
        min_temp = min(e["temperature"] for e in data)
        
        stats_text = f"📊 Всего: {total} | 🌡️ Средняя: {avg_temp:.1f}°C | "
        stats_text += f"📈 Макс: {max_temp:.1f}°C | 📉 Мин: {min_temp:.1f}°C | "
        stats_text += f"☔ Дней с осадками: {rainy_days}"
        
        self.stats_label.config(text=stats_text)
        
        # Обновление информационной строки
        if filtered is not None and len(filtered) != len(self.entries):
            self.info_label.config(text=f"Показано {total} из {len(self.entries)} записей")
        else:
            self.info_label.config(text=f"Всего записей в дневнике: {len(self.entries)}")
    
    def save_data(self) -> None:
        """Сохранение данных в JSON файл"""
        try:
            with open(self.data_file, "w", encoding="utf-8") as f:
                json.dump(self.entries, f, ensure_ascii=False, indent=2)
        except Exception as e:
            messagebox.showerror("Ошибка сохранения", f"Не удалось сохранить данные:\n{str(e)}")
    
    def load_data(self) -> None:
        """Загрузка данных из JSON файла"""
        if os.path.exists(self.data_file):
            try:
                with open(self.data_file, "r", encoding="utf-8") as f:
                    loaded = json.load(f)
                    if isinstance(loaded, list):
                        self.entries = loaded
                    else:
                        self.entries = []
            except Exception as e:
                print(f"Ошибка загрузки данных: {e}")
                self.entries = []
        else:
            # Добавляем примеры записей для демонстрации
            self.entries = [
                {
                    "date": "2026-05-01",
                    "temperature": 18.5,
                    "description": "Солнечно, легкий ветер",
                    "precipitation": "Нет"
                },
                {
                    "date": "2026-05-02",
                    "temperature": 12.0,
                    "description": "Пасмурно, моросит дождь",
                    "precipitation": "Да"
                },
                {
                    "date": "2026-05-03",
                    "temperature": 22.0,
                    "description": "Ясно, тепло",
                    "precipitation": "Нет"
                }
            ]
            self.save_data()
    
    def on_closing(self) -> None:
        """Обработчик закрытия окна"""
        if messagebox.askokcancel("Выход", "Вы уверены, что хотите выйти?"):
            self.save_data()
            self.root.destroy()


def main():
    """Точка входа в приложение"""
    try:
        root = tk.Tk()
        app = WeatherDiary(root)
        root.mainloop()
    except Exception as e:
        print(f"Критическая ошибка при запуске приложения: {e}")
        messagebox.showerror("Ошибка запуска", f"Не удалось запустить приложение:\n{str(e)}")


if __name__ == "__main__":
    main()
1. **Скачайте файл** `weather_diary.py`
2. **Запустите через терминал/командную строку:**

```bash
python weather_diary.py
Панель добавления записи — поля для ввода данных о погоде

Панель фильтрации — инструменты для фильтрации записей

Таблица с записями — отображение всех записей о погоде

Информационная панель — статистика и кнопка удаления

Пошаговая инструкция
1️⃣ Добавление новой записи
Введите дату в формате ГГГГ-ММ-ДД (например, 2026-05-15)

Введите температуру (целое или дробное число, можно с минусом)

Введите описание погоды (минимум 3 символа)

Отметьте наличие осадков (если есть)

Нажмите кнопку «Добавить запись»

Правила валидации:

❌ Дата должна быть в формате ГГГГ-ММ-ДД

❌ Температура должна быть числом

❌ Описание не может быть пустым (минимум 3 символа)

⚠️ При повторной дате программа спросит о замене записи

2️⃣ Фильтрация записей
По дате:

Введите дату в поле «Фильтр по дате»

Нажмите «Применить»

Для отображения всех записей нажмите «Сбросить»

По температуре:

Выберите один из вариантов:

Все — отображать все записи

Выше +10°C — только тёплые дни

Ниже или равно +10°C — только холодные дни

3️⃣ Просмотр записей
Все записи отображаются в таблице с колонками:

Дата

Температура

Описание погоды

Осадки (Да/Нет)

Записи автоматически сортируются по дате

4️⃣ Удаление записи
Выберите запись в таблице (щёлкните по ней)

Нажмите кнопку «Удалить выбранную запись»

Подтвердите удаление

5️⃣ Просмотр статистики
В правом нижнем углу отображается:

Общее количество записей

Средняя температура

Максимальная температура

Минимальная температура

Количество дней с осадками

🧪 Примеры использования (тесты)
Тест 1: Добавление корректной записи
Действие	Ожидаемый результат
Дата: 2026-05-20, Температура: 20, Описание: Солнечно, Осадки: Нет	Сообщение об успехе
Запись появляется в таблице	Да
Статистика обновляется	✅
Тест 2: Проверка валидации даты
Действие	Ожидаемый результат
Дата: 20.05.2026	❌ Ошибка: неверный формат
Дата: 2026-13-45	❌ Ошибка: неверный формат
Дата: пустое поле	❌ Ошибка: поле обязательно
Дата: 2026-05-20	✅ Валидация пройдена
Тест 3: Проверка валидации температуры
Действие	Ожидаемый результат
Температура: двадцать	❌ Ошибка: должна быть числом
Температура: -15	✅ Валидация пройдена
Температура: 10.5	✅ Валидация пройдена
Температура: пустое поле	❌ Ошибка: поле обязательно
Тест 4: Проверка валидации описания
Действие	Ожидаемый результат
Описание: С (1 символ)	❌ Ошибка: минимум 3 символа
Описание: пустое поле	❌ Ошибка: поле обязательно
Описание: Солнечно	✅ Валидация пройдена
Тест 5: Фильтрация по дате
Действие	Ожидаемый результат
Добавить записи за 2026-05-01, 2026-05-02, 2026-05-03	Все 3 записи в таблице
Фильтр по дате: 2026-05-02	Показана только 1 запись
Статус фильтра: «показаны записи только за 2026-05-02»	✅
Нажать «Сбросить»	Показаны все 3 записи
Тест 6: Фильтрация по температуре
Действие	Ожидаемый результат
Записи с температурами: 5, 12, 18, 8, 20	Все 5 записей в таблице
Выбрать «Выше +10°C»	Показаны записи с 12, 18, 20
Выбрать «Ниже или равно +10°C»	Показаны записи с 5, 8
Статистика обновляется для отфильтрованных записей	✅
Тест 7: Удаление записи
Действие	Ожидаемый результат
Выбрать запись → «Удалить выбранную запись» → Подтвердить	Запись удалена из таблицы
Файл JSON обновлён	✅
Статистика пересчитана	✅
Тест 8: Сохранение и загрузка данных
Действие	Ожидаемый результат
Добавить 3 записи	Файл weather_data.json создан
Закрыть и открыть приложение	Записи загружены из файла
Формат JSON корректный	{date, temperature, description, precipitation}
📁 Структура проекта
text
WeatherDiary/
│
├── weather_diary.py          # Основной код приложения (~500 строк)
├── weather_data.json         # Файл с данными (создаётся автоматически)
├── README.md                 # Документация
└── .gitignore                # Игнорируемые файлы для Git
💾 Формат JSON-файла
Пример содержимого weather_data.json:

json
[
  {
    "date": "2026-05-01",
    "temperature": 18.5,
    "description": "Солнечно, легкий ветер",
    "precipitation": "Нет"
  },
  {
    "date": "2026-05-02",
    "temperature": 12.0,
    "description": "Пасмурно, моросит дождь",
    "precipitation": "Да"
  },
  {
    "date": "2026-05-03",
    "temperature": 22.0,
    "description": "Ясно, тепло",
    "precipitation": "Нет"
  }
]
🐛 Устранение неполадок
Проблема	Решение
No module named 'tkinter'	На Linux: sudo apt-get install python3-tk
Приложение не запускается	Проверьте версию Python: python --version
Не сохраняются данные	Проверьте права на запись в папке
Ошибка кодировки	Убедитесь, что файл сохранён в UTF-8
Не отображаются записи	Проверьте файл weather_data.json на наличие данных
🔄 Git и репозиторий
Инициализация репозитория
bash
# Инициализация
git init

# Добавление файлов
git add weather_diary.py README.md .gitignore

# Коммит
git commit -m "Initial commit: Weather Diary v1.0"

# Добавление удалённого репозитория (замените USERNAME)
git remote add origin https://github.com/USERNAME/weather-diary.git

# Публика
