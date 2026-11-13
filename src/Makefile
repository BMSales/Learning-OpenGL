CFLAGS = -std=c++17 -O2
LDFLAGS = -lglfw -lGL -lX11 -lpthread -lXrandr -lXi -ldl

compile:
	g++ $(CFLAGS) -o ./bin/program *.cpp include/*.cpp include/imgui/*.cpp glad/src/glad.c $(LDFLAGS)


run:
	./bin/program

clean:
	rm -f ./bin/program
	rm imgui.ini
