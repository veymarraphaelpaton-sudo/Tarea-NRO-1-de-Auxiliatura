# Tarea-NRO-1-de-Auxiliatura
1.
class Anime:
def init (self, nombre, genero, nroEpisodios)
self.nombre = nombre
self.genero = genero
self. nroEpisodios = nroEpisodios
self. episodios = []
al = Anime ("Death Note", "Dramatico", 25)
a2 = Anime ("Blue Lock", "Accion", 25)
print("Se crearon dos objetos de la clase Anime correctamente")
2.
class Televisor:
def __init__ (self, marca=None, resolucion=None, tipo=None):
self.__marca = marca
self.__resolucion = resolucion
self.__tipo = tipo

def toString(self):

return "Marca: " + str(self.__marca)+\
"Resolucion: " + str(self.__resolucion)+\
"Tipo: " + str(self.__tipo)

tl = Televisor ("Xiaomi", 55, "OLED")
t2 = Televisor()
print(tl.toString())
print(t2.toString())

3.
class Instrumento:
    def __init__(self, nombre, material, tipo):
        self.__nombre = nombre
        self.__material = material
        self.__tipo = tipo

    def toString(self):
        return "Nombre: " + str(self.__nombre) + \
               " Material: " + str(self.__material) + \
               " Tipo: " + str(self.__tipo)

    def getNombre(self):
        return self.__nombre

    def getMaterial(self):
        return self.__material

    def getTipo(self):
        return self.__tipo

    def setNombre(self, nombre):
        self.__nombre = nombre

    def setMaterial(self, material):
        self.__material = material

    def setTipo(self, tipo):
        self.__tipo = tipo


i1 = Instrumento("Guitarra", "Madera", "Cuerda")

print(i1.toString())

# Cambiar tipo
i1.setTipo("Electrica")

print("Nuevo tipo:", i1.getTipo())