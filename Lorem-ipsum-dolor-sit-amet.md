Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nulla finibus est et sollicitudin molestie. Pellentesque egestas finibus dui quis interdum. Sed at auctor nisl, ut rhoncus ex. Proin cursus quam vitae arcu pretium, id rhoncus sapien mollis. Curabitur hendrerit enim eu dolor posuere, id tempor leo rhoncus. Quisque aliquam, metus cursus molestie dictum, elit metus consectetur nibh, id vehicula orci ligula non massa. Nam sed neque quis sem molestie porta. In est lorem, mollis ac lobortis sed, facilisis vitae leo. Curabitur id tortor pretium, ultricies felis in, feugiat nisi. Nullam rhoncus pharetra laoreet. Vestibulum tristique dictum lobortis. Vestibulum et vulputate nibh. Phasellus sed cursus ante, id posuere diam.

Основное внимание уделяется созданию многопользовательской игры на Emscripten, SDL2, socket.io, nodejs. 

Изучаем Emscripten
Компиляция простой программы описана на http://kripken.github.io/emscripten-site/docs/getting_started/Tutorial.html#running-emscripten 

Код простого примера использования SDL2 и emcc: https://gist.github.com/derofim/c00a8ce4c7233862ecdd 

Компилировать командой emcc source.cpp -s USE_SDL=2 -s FULL_ES2=1 --preload-file res/img -o publish\emsripten\index.html -O3 -s ALLOW_MEMORY_GROWTH=1 -s USE_SDL_IMAGE=2 -s USE_SDL_TTF=2 -s SDL2_IMAGE_FORMATS="['png']" 

Здесь res/img - папка с ресурсами, publish\emsripten\index.html - результат компиляции. 

## Cmake + Emscripten
***

Попробуем скомпилировать с помощью более удобного способа. Я предпочитаю cmake, им можно сгенерировать файлы для редактора ( call cmake .. -G"Visual Studio 14" ), а также готовую программу ( cmake --build . ) 

Скачиваем в одну папку файлы https://gist.github.com/derofim/c052308cc863fbfbb893 

Наиболее интересны файлы CMakeLists.txt, emc-cmk.bat, shell.html. 

emc-cmk.bat - главный скрипт, его запускаем для построения. 

CMakeLists.txt используется для компиляции нужных нам файлов, при желании можно использовать другие генераторы (пример cmk.bat) 

То же можно было сделать и с помощью emcc вручную (пример в build.bat) и даже используя gcc (пример gpp.bat) 

Создание .lib библиотек и Emscripten
Задача - использовать библиотеку lib в проекте main. 

Содержимое папки testlib: https://gist.github.com/derofim/7cfbafa452a1569d5f1f 

Компилируем библиотеку получая .bc файл (флаг -I говорит о папке с заголовочными файлами): 

call emcc lib.cpp -I"%folder%" -o lib.bc -O3 -Werror 

Компилируем проект: 

Соделржимое папки mainlib: https://gist.github.com/derofim/7fac8602b61c0c75e845 

`call emcc main.cpp lib.bc -I"%folder%" -I"D:\CppTests\testlib\testlib" -o index.html -O2 -Werror -s WARN_ON_UNDEFINED_SYMBOLS=1 `

Вызов javascript функций
Простой способ (далеко не самый лучший) - использование EM_ASM, т.е. код на javascript вставляется в C++. Из javascript функции можно вызывать с помощью cwrap. Не забываем оборачивать функции в extern "C" { ... }, добав

Vestibulum ante ipsum primis in faucibus orci luctus et ultrices posuere cubilia Curae; Cras aliquam, sem ultrices mattis finibus, est nunc dictum nunc, sit amet tempor leo nisi interdum nunc. Nulla facilisi. Ut semper justo maximus tellus gravida, vitae porttitor sem varius. Nullam egestas semper efficitur. Quisque et fringilla libero. Aenean ac congue ipsum. Aliquam et massa vitae sapien maximus aliquam. Fusce varius laoreet volutpat. In sollicitudin suscipit metus, in convallis nunc venenatis eget. In consectetur ante sit amet maximus vestibulum. Vestibulum et massa at mauris convallis rhoncus eu eu purus. In molestie tortor a tempor varius. Fusce iaculis vehicula risus quis blandit. Fusce et tincidunt diam. Duis eget ultricies urna.

Fusce efficitur, augue in ultrices pharetra, libero velit gravida ipsum, ac aliquet risus purus quis magna. Nam bibendum posuere accumsan. Aliquam sagittis, eros a aliquet consectetur, sapien elit malesuada tellus, vel ornare nibh tellus ut elit. Fusce eget lacinia orci. Vivamus dapibus iaculis dolor. Sed convallis purus rhoncus nisi bibendum commodo. Sed aliquam tincidunt porttitor. Vivamus in mauris consectetur, rhoncus ipsum id, mattis lorem. Aenean vestibulum, risus iaculis consectetur convallis, lacus lacus tristique erat, et sodales nulla est non lacus. Vestibulum porta orci sed magna sollicitudin posuere. Sed at tincidunt orci, sit amet vulputate tellus. Sed laoreet, velit at ullamcorper viverra, sapien purus rutrum diam, vel maximus metus eros a erat. Sed iaculis ipsum ac lacus tempor, sit amet consectetur turpis fringilla. Praesent ipsum ex, sollicitudin egestas scelerisque ut, pulvinar nec massa. Mauris eu odio hendrerit, finibus nibh suscipit, gravida sapien.

Phasellus vitae tellus sapien. Etiam non lacus vel justo accumsan tristique. Sed vitae nibh a mauris pretium consequat. Vivamus porttitor fermentum nisl, eu mattis mauris ultricies quis. Donec vel risus sodales, molestie lectus in, eleifend purus. Cras fringilla sagittis vulputate. Praesent vestibulum id ante id fermentum. Suspendisse aliquet lectus risus, et bibendum justo aliquam sit amet. Nulla nec vehicula risus. Donec laoreet purus at fringilla malesuada.

Ut lacinia nec ipsum a consectetur. Sed congue ullamcorper ligula, ut imperdiet mi aliquet sed. Sed consequat tristique mauris, cursus convallis felis venenatis eu. Pellentesque efficitur libero ante, at consequat velit interdum quis. Quisque elit nibh, varius eget dolor sit amet, ultricies rutrum purus. Suspendisse vitae enim vitae nisl dapibus ornare. Sed pharetra sagittis tellus at tincidunt. Pellentesque aliquam lectus quis nisi molestie, id feugiat nisl interdum. Fusce felis tellus, interdum nec ultricies id, pretium eu libero. Vestibulum ante ipsum primis in faucibus orci luctus et ultrices posuere cubilia Curae; Curabitur id semper libero, eget ornare odio.