[Welcome to the rubyinstaller2 wiki!
](https://github.com/barionleg/rubyinstaller2/wiki/Home)

https://github.com/barionleg/rubyinstaller2/tree/RubyInstaller-3.4.4-2

How to download webbsite from Archive?

Как скачать сайт с вебархива?

<html>
<body>
<!--StartFragment-->
<p>Приступим! Эта инструкция подойдёт тем, кому необходимо восстановить от нескольких десятков до тысяч страниц.</p>
--
    
   <h3 id="install">Установка Ruby в Windows</h3>
    
   <p><strong>Ruby</strong> — популярный язык программирования, на котором создано множество полезных утилит, таких как WPScan, WhatWeb, Wayback Machine Downloader и другие.</p>
    
   <p>Нас интересует именно <strong>Wayback Machine Downloader</strong>, поэтому начнём с установки Ruby в Windows.</p>
    
   <p>Перейдите на страницу загрузки установщика: <a href="https://rubyinstaller.org/downloads/">https://rubyinstaller.org/downloads</a></p>
    
   <p>Там вы увидите несколько версий установщиков, отличающихся составом файлов. Все они включают в себя язык Ruby, среду выполнения, документацию и прочее.</p>
    
   <div class="alert alert-recommendation" role="alert" style="color: #3C4858;background-color: #f2f5f7;padding: 15px;margin-bottom: 20px;border: 1px solid transparent;border-radius: 4px;">
   Если вы не уверены, какую версию выбрать, рекомендуем использовать:
   <a href="https://github.com/oneclick/rubyinstaller2/releases/download/RubyInstaller-3.2.3-1/rubyinstaller-devkit-3.2.3-1-x64.exe">Ruby+Devkit * (x64)</a>.
   </div>
    
   <p>Этот установщик обеспечивает совместимость с большинством gem-пакетов и включает MSYS2-Devkit, позволяющий компилировать C-расширения сразу после установки.</p>
    
   <ol>
   <li>Запустите скачанный файл.</li>
   <li>Согласитесь с лицензионным соглашением.</li>
   <li>Установите все предложенные компоненты (оставьте галочки по умолчанию).</li>
   </ol>
    
   <div class="alert alert-note" role="alert" style="color: #6E6542;background-color: #FFFAEB;padding: 15px;margin-bottom: 20px;border: 1px solid transparent;border-radius: 4px;">
   Рекомендуется установить MSYS2 — консольное окружение с Linux-подобными функциями, аналог Cygwin, но с более широкими возможностями.
   </div>
    
   <p>В последнем окне установки оставьте галочку для настройки инструментов MSYS2 и нажмите <strong>Finish</strong>.</p>
    
   <p>Затем произойдёт установка компонентов Ruby:</p>

___
___
    
   ![image](https://github.com/user-attachments/assets/58efea9e-36c8-4708-800e-1336f8ad2ae0)

___
___
    
   <div style="position: relative; display: inline-block; max-width: 100%;"><button onclick="copyCode(this)" style="position: absolute; right: 0; z-index: 10; background: none; border: none; cursor: pointer; padding: 5px;"><svg class="icon icon-tabler icons-tabler-outline icon-tabler-copy" fill="none" height="24" stroke="#5e636e" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" viewbox="0 0 24 24" width="24" xmlns="http://www.w3.org/2000/svg"> <path d="M0 0h24v24H0z" fill="none" stroke="none"></path> <path d="M7 7m0 2.667a2.667 2.667 0 0 1 2.667 -2.667h8.666a2.667 2.667 0 0 1 2.667 2.667v8.666a2.667 2.667 0 0 1 -2.667 2.667h-8.666a2.667 2.667 0 0 1 -2.667 -2.667z"></path> <path d="M4.012 16.737a2.005 2.005 0 0 1 -1.012 -1.737v-10c0 -1.1 .9 -2 2 -2h10c.75 0 1.158 .385 1.5 1"></path> </svg></button>
    
   <pre>
   1 - MSYS2 base installation
   2 - MSYS2 system update (optional)
   3 - MSYS2 and MINGW development toolchain
   Which components shall be installed? If unsure press ENTER [1,3]
   </pre>
    
   </div>
    
   <p>Нажмите <strong>Enter</strong> и установите все компоненты по умолчанию.</p>
    
   <p>После завершения установки нажмите <strong>ENTER</strong> для выхода.</p>
    
![image](https://github.com/user-attachments/assets/4fda5ef5-aea1-4ff6-8947-e6e8fff9a026)

    
   <p>Готово — Ruby установлен в Windows 10.</p>
    
   <h3 id="start">Запуск программы Ruby в Windows</h3>
    
   <p>Нас интересует утилита <strong>Wayback Machine Downloader</strong>, предназначенная для восстановления сайтов из веб-архива.</p>
    
   <p>Для её установки выполните следующее:</p>
    
   <ol>
   <li>Откройте командную строку: нажмите <strong>Win + R</strong>, введите <code>cmd</code> и нажмите <strong>ENTER</strong>.</li>
   </ol>
    
   
![image](https://github.com/user-attachments/assets/8a5116cc-060c-426b-89ac-aee623af8e52)

    
   <p>Введите команду:</p>
    
   <div style="position: relative; display: inline-block; max-width: 100%;"><button onclick="copyCode(this)" style="position: absolute; right: 0; z-index: 10; background: none; border: none; cursor: pointer; padding: 5px;"><svg class="icon icon-tabler icons-tabler-outline icon-tabler-copy" fill="none" height="24" stroke="#5e636e" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" viewbox="0 0 24 24" width="24" xmlns="http://www.w3.org/2000/svg"> <path d="M0 0h24v24H0z" fill="none" stroke="none"></path> <path d="M7 7m0 2.667a2.667 2.667 0 0 1 2.667 -2.667h8.666a2.667 2.667 0 0 1 2.667 2.667v8.666a2.667 2.667 0 0 1 -2.667 2.667h-8.666a2.667 2.667 0 0 1 -2.667 -2.667z"></path> <path d="M4.012 16.737a2.005 2.005 0 0 1 -1.012 -1.737v-10c0 -1.1 .9 -2 2 -2h10c.75 0 1.158 .385 1.5 1"></path> </svg></button>
    
   <pre>
   gem install wayback_machine_downloader
   </pre>
    
   </div>
    
   <p>Проверьте установку с помощью команды:</p>
    
   <div style="position: relative; display: inline-block; max-width: 100%;"><button onclick="copyCode(this)" style="position: absolute; right: 0; z-index: 10; background: none; border: none; cursor: pointer; padding: 5px;"><svg class="icon icon-tabler icons-tabler-outline icon-tabler-copy" fill="none" height="24" stroke="#5e636e" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" viewbox="0 0 24 24" width="24" xmlns="http://www.w3.org/2000/svg"> <path d="M0 0h24v24H0z" fill="none" stroke="none"></path> <path d="M7 7m0 2.667a2.667 2.667 0 0 1 2.667 -2.667h8.666a2.667 2.667 0 0 1 2.667 2.667v8.666a2.667 2.667 0 0 1 -2.667 2.667h-8.666a2.667 2.667 0 0 1 -2.667 -2.667z"></path> <path d="M4.012 16.737a2.005 2.005 0 0 1 -1.012 -1.737v-10c0 -1.1 .9 -2 2 -2h10c.75 0 1.158 .385 1.5 1"></path> </svg></button>
    
   <pre>
   wayback_machine_downloader --help
   </pre>
    
   </div>
    
   <p>Запустите пробное восстановление сайта:</p>
    
   <div style="position: relative; display: inline-block; max-width: 100%;"><button onclick="copyCode(this)" style="position: absolute; right: 0; z-index: 10; background: none; border: none; cursor: pointer; padding: 5px;"><svg class="icon icon-tabler icons-tabler-outline icon-tabler-copy" fill="none" height="24" stroke="#5e636e" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" viewbox="0 0 24 24" width="24" xmlns="http://www.w3.org/2000/svg"> <path d="M0 0h24v24H0z" fill="none" stroke="none"></path> <path d="M7 7m0 2.667a2.667 2.667 0 0 1 2.667 -2.667h8.666a2.667 2.667 0 0 1 2.667 2.667v8.666a2.667 2.667 0 0 1 -2.667 2.667h-8.666a2.667 2.667 0 0 1 -2.667 -2.667z"></path> <path d="M4.012 16.737a2.005 2.005 0 0 1 -1.012 -1.737v-10c0 -1.1 .9 -2 2 -2h10c.75 0 1.158 .385 1.5 1"></path> </svg></button>
    
   <pre>
   wayback_machine_downloader http://raduga-kanevsk.ucoz.ru
   </pre>
    
   </div>
    
   <div class="alert alert-note" role="alert" style="color: #6E6542;background-color: #FFFAEB;padding: 15px;margin-bottom: 20px;border: 1px solid transparent;border-radius: 4px;">
   Замените <em>http://raduga-kanevsk.ucoz.ru</em> на адрес своего сайта.
   </div>
    
![image](https://github.com/user-attachments/assets/34a359db-cc97-4072-8283-a948a61a462a)

    
   <p>Архив сайта будет сохранён в папке <strong>websites</strong>, которая находится по пути:</p>
    
   <div style="position: relative; display: inline-block; max-width: 100%;"><button onclick="copyCode(this)" style="position: absolute; right: 0; z-index: 10; background: none; border: none; cursor: pointer; padding: 5px;"><svg class="icon icon-tabler icons-tabler-outline icon-tabler-copy" fill="none" height="24" stroke="#5e636e" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" viewbox="0 0 24 24" width="24" xmlns="http://www.w3.org/2000/svg"> <path d="M0 0h24v24H0z" fill="none" stroke="none"></path> <path d="M7 7m0 2.667a2.667 2.667 0 0 1 2.667 -2.667h8.666a2.667 2.667 0 0 1 2.667 2.667v8.666a2.667 2.667 0 0 1 -2.667 2.667h-8.666a2.667 2.667 0 0 1 -2.667 -2.667z"></path> <path d="M4.012 16.737a2.005 2.005 0 0 1 -1.012 -1.737v-10c0 -1.1 .9 -2 2 -2h10c.75 0 1.158 .385 1.5 1"></path> </svg></button>
    
   <pre>
   C:&#92;Users&#92;Имя_пользователя&#92;websites
   </pre>
    
   </div>
    
   <p>Или: <em>Этот компьютер → Локальный диск (C:) → Пользователи → [Ваш профиль] → websites</em>.</p>
    
   <h3 id="downsite">Скачивание сайта с web.archive.org на определённую дату</h3>
    
   <p>На сайте <a href="https://web.archive.org">web.archive.org</a> введите адрес нужного сайта и нажмите ENTER.</p>
    
   <p>В появившемся календаре выберите диапазон дат — <strong>начальную</strong> и <strong>конечную</strong>.</p>
    
![image](https://github.com/user-attachments/assets/cd0371b5-666d-4b4d-9d89-34a17463a974)

    
   <p>Скопируйте ссылку, как показано ниже:</p>
    
   <div style="position: relative; display: inline-block; max-width: 100%;"><button onclick="copyCode(this)" style="position: absolute; right: 0; z-index: 10; background: none; border: none; cursor: pointer; padding: 5px;"><svg class="icon icon-tabler icons-tabler-outline icon-tabler-copy" fill="none" height="24" stroke="#5e636e" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" viewbox="0 0 24 24" width="24" xmlns="http://www.w3.org/2000/svg"> <path d="M0 0h24v24H0z" fill="none" stroke="none"></path> <path d="M7 7m0 2.667a2.667 2.667 0 0 1 2.667 -2.667h8.666a2.667 2.667 0 0 1 2.667 2.667v8.666a2.667 2.667 0 0 1 -2.667 2.667h-8.666a2.667 2.667 0 0 1 -2.667 -2.667z"></path> <path d="M4.012 16.737a2.005 2.005 0 0 1 -1.012 -1.737v-10c0 -1.1 .9 -2 2 -2h10c.75 0 1.158 .385 1.5 1"></path> </svg></button>
    
   <pre>
   Начало: http://web.archive.org/web/20230327194856/http://raduga-kanevsk.ucoz.ru
   Конец: http://web.archive.org/web/20231003201927/http://raduga-kanevsk.ucoz.ru
   </pre>
    
   </div>
    
   <p>Введите команду в консоли:</p>
    
   <div style="position: relative; display: inline-block; max-width: 100%;"><button onclick="copyCode(this)" style="position: absolute; right: 0; z-index: 10; background: none; border: none; cursor: pointer; padding: 5px;"><svg class="icon icon-tabler icons-tabler-outline icon-tabler-copy" fill="none" height="24" stroke="#5e636e" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" viewbox="0 0 24 24" width="24" xmlns="http://www.w3.org/2000/svg"> <path d="M0 0h24v24H0z" fill="none" stroke="none"></path> <path d="M7 7m0 2.667a2.667 2.667 0 0 1 2.667 -2.667h8.666a2.667 2.667 0 0 1 2.667 2.667v8.666a2.667 2.667 0 0 1 -2.667 2.667h-8.666a2.667 2.667 0 0 1 -2.667 -2.667z"></path> <path d="M4.012 16.737a2.005 2.005 0 0 1 -1.012 -1.737v-10c0 -1.1 .9 -2 2 -2h10c.75 0 1.158 .385 1.5 1"></path> </svg></button>
    
   <pre>
   wayback_machine_downloader -f20230327194856 -t20231003201927 raduga-kanevsk.ucoz.ru
   </pre>
    
   </div>
    
   <p>Сайт будет восстановлен по заданному периоду. Все файлы сохраняются в папке:</p>
    
   <pre>
   C:&#92;Users&#92;Имя_пользователя&#92;websites&#92;raduga-kanevsk.ucoz.ru
   </pre>
    
   <h3 id="downfile">Скачивание только нужных файлов (изображения, скрипты, стили)</h3>
    
   <p>Если вам не нужен весь сайт, а только определённые типы файлов, используйте фильтр:</p>
    
   <div style="position: relative; display: inline-block; max-width: 100%;"><button onclick="copyCode(this)" style="position: absolute; right: 0; z-index: 10; background: none; border: none; cursor: pointer; padding: 5px;"><svg class="icon icon-tabler icons-tabler-outline icon-tabler-copy" fill="none" height="24" stroke="#5e636e" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" viewbox="0 0 24 24" width="24" xmlns="http://www.w3.org/2000/svg"> <path d="M0 0h24v24H0z" fill="none" stroke="none"></path> <path d="M7 7m0 2.667a2.667 2.667 0 0 1 2.667 -2.667h8.666a2.667 2.667 0 0 1 2.667 2.667v8.666a2.667 2.667 0 0 1 -2.667 2.667h-8.666a2.667 2.667 0 0 1 -2.667 -2.667z"></path> <path d="M4.012 16.737a2.005 2.005 0 0 1 -1.012 -1.737v-10c0 -1.1 .9 -2 2 -2h10c.75 0 1.158 .385 1.5 1"></path> </svg></button>
    
   <pre>
   wayback_machine_downloader https://site.clan.su --only "/&#92;.(gif\jpg\jpeg\png\js\ttf\woff\woff2\eot\svg)$/i" --directory downloaded-backup/
   </pre>
    
   </div>
    
   <p>Просто замените <code>https://site.clan.su</code> на адрес своего сайта.</p>
    
   <p>Файлы будут сохранены в папке:</p>
    
   <div style="position: relative; display: inline-block; max-width: 100%;"><button onclick="copyCode(this)" style="position: absolute; right: 0; z-index: 10; background: none; border: none; cursor: pointer; padding: 5px;"><svg class="icon icon-tabler icons-tabler-outline icon-tabler-copy" fill="none" height="24" stroke="#5e636e" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" viewbox="0 0 24 24" width="24" xmlns="http://www.w3.org/2000/svg"> <path d="M0 0h24v24H0z" fill="none" stroke="none"></path> <path d="M7 7m0 2.667a2.667 2.667 0 0 1 2.667 -2.667h8.666a2.667 2.667 0 0 1 2.667 2.667v8.666a2.667 2.667 0 0 1 -2.667 2.667h-8.666a2.667 2.667 0 0 1 -2.667 -2.667z"></path> <path d="M4.012 16.737a2.005 2.005 0 0 1 -1.012 -1.737v-10c0 -1.1 .9 -2 2 -2h10c.75 0 1.158 .385 1.5 1"></path> </svg></button>
    
   <pre>C:&#92;Users&#92;Имя_пользователя&#92;downloaded-backup</pre>
    
   </div>
    
   <p>Откройте папку и восстановите необходимые элементы, например, случайно удалённые с FTP-аккаунта.</p>
    
   <ul>
   <li><a href="https://github.com/hartator/wayback-machine-downloader">Документация по Wayback Machine Downloader</a></li>
   </ul>

<!--EndFragment-->
</body>
</html>
