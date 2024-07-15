#1y2 python en visual studio code (ide):)
![Screen Shot 2024-07-14 at 18 35 36](https://github.com/user-attachments/assets/41d68194-f36a-43c0-8217-52935d51503f)

#3un programa que muestre por pantalla la cadena Hola Mundo:
![Screen Shot 2024-07-14 at 20 07 28](https://github.com/user-attachments/assets/07cdc9ce-d94e-4d5c-9bb0-d2d2e0db807d)
print("Hola Mundo")


#4Almacenar la cadena "Hola Mundo" en una variable
![Screen Shot 2024-07-14 at 20 11 01](https://github.com/user-attachments/assets/1d5235f6-2f3d-4095-9491-f68f36d2d430)
mensaje = "Hola Mundo"

print(mensaje)

#5Preguntar el nombre del usuario
![Screen Shot 2024-07-14 at 20 13 14](https://github.com/user-attachments/assets/063fee8a-928b-40a0-91f7-bcf859a48466)
nombre = input("Por favor, introduce tu nombre: ")

print(f"¡Hola {nombre}!")

#6Calcular la operación ((3 + 2) / (2 * 5)) ^ 2
![Screen Shot 2024-07-14 at 20 21 45](https://github.com/user-attachments/assets/6a3c3a02-fcf8-44b6-8cb6-fa96e0daaa2a)
resultado = ((3 + 2) / (2 * 5)) ** 2

print(f"El resultado de la operación ((3 + 2) / (2 * 5)) ^ 2 es: {resultado}")

#7Preguntar el número de horas trabajadas
![Screen Shot 2024-07-14 at 20 47 15](https://github.com/user-attachments/assets/4134ea40-80cb-4c2e-87aa-767af041ff8b)
horas_trabajadas = float(input("Introduce el número de horas trabajadas: "))

coste_por_hora = float(input("Introduce el coste por hora: "))

paga = horas_trabajadas * coste_por_hora

print(f"La paga correspondiente es: {paga}")

#8Preguntar al usuario un entero positivo
![Screen Shot 2024-07-14 at 20 51 59](https://github.com/user-attachments/assets/14744c5e-1135-4c57-90dd-39a3a9c55dc0)
n = int(input("Introduce un entero positivo: "))

suma = n * (n + 1) // 2

print(f"La suma de los primeros {n} enteros positivos es: {suma}")

#8Solicitar al usuario el peso en kg y la estatura en metros
![Screen Shot 2024-07-14 at 21 03 56](https://github.com/user-attachments/assets/b5a2a080-bd2a-4746-a4b6-3cd5a6b12312)
peso = float(input("Ingresa tu peso en kg: "))

estatura = float(input("Ingresa tu estatura en metros: "))

imc = peso / (estatura ** 2)

print(f"Tu índice de masa corporal es {imc:.2f}")

#9Definir el peso de cada engrane y cilindro en gramos
![Screen Shot 2024-07-14 at 21 13 25](https://github.com/user-attachments/assets/dcf4a45f-db40-4030-8d6e-7016fcc05e76)
peso_engrane = 112  # peso de cada engrane en gramos

peso_cilindro = 75  # peso de cada cilindro en gramos

num_engranes = int(input("Ingrese el número de engranes vendidos: "))

num_cilindros = int(input("Ingrese el número de cilindros vendidos: "))

peso_total = num_engranes * peso_engrane + num_cilindros * peso_cilindro

print(f"El peso total del paquete que será enviado es {peso_total} gramos.")

#10Definir el precio habitual de una barra de pan y el descuento por no ser del día
![Screen Shot 2024-07-14 at 21 20 33](https://github.com/user-attachments/assets/b29f86e8-52c7-4a9f-96f1-ceb2adace287)
precio_normal = 3.49  # precio de una barra de pan normal en pesos

descuento = 0.60  # descuento del 60% por no ser del día

barras_no_dia = int(input("Ingrese el número de barras de pan no del día vendidas: "))

costo_total_sin_descuento = barras_no_dia * precio_normal

descuento_aplicado = costo_total_sin_descuento * descuento

costo_final = costo_total_sin_descuento - descuento_aplicado

print(f"Precio habitual de una barra de pan: ${precio_normal:.2f} pesos")

print(f"Descuento aplicado por no ser del día: {descuento * 100}%")

print(f"Costo final total: ${costo_final:.2f} pesos")


#11es o no es mayor de edad 
![Screen Shot 2024-07-14 at 20 29 18](https://github.com/user-attachments/assets/1fc73725-3749-483b-a800-047d72886c52)
Edad=int(input("¿Cuántos años tienes?: "))

if Edad>17:

print("Eres mayor de edad :D")

else:

print("Eres menor de edad :D")

#12Definir la contraseña almacenada
![Screen Shot 2024-07-14 at 21 26 41](https://github.com/user-attachments/assets/29d6b2ed-21d0-49f4-bc3c-92e8c5679180)
contrasena_guardada = "Hola123"  # Ejemplo de contraseña almacenada

contrasena_usuario = input("Ingrese la contraseña: ")

if contrasena_usuario.lower() == contrasena_guardada.lower():

print("¡La contraseña es correcta!")

else:

print("La contraseña ingresada es incorrecta.")

#13dos numeros y dividir  
![Screen Shot 2024-07-14 at 21 31 23](https://github.com/user-attachments/assets/e62db128-1f3f-4bc6-b8a8-288e44114401)
numero1 = float(input("ingresar numero"))

numero2= float(input("ingresar numero"))

if numero2 == 0:

print("error")

else :

division = numero1 / numero2

print("la division de", numero1, "la division de", numero2 , "es:", division)

#14par _ impar 
![Screen Shot 2024-07-14 at 21 37 25](https://github.com/user-attachments/assets/6e1ffa7e-98a8-439f-9741-c2bcd6ab3be5)
numero=int(input("digitar un numero"))

if numero %2 == 0:

print("el numero" , numero, "es par")

else:

print("el numero",numero,"es impar")

#15Solicitar al usuario una palabra
![Screen Shot 2024-07-14 at 21 42 07](https://github.com/user-attachments/assets/ff15a01f-a9bf-4cfc-a70c-44d585dc068d)
palabra = input("Ingrese una palabra: ")

for _ in range(10):
    
print(palabra)

#16Solicitar al usuario un número entero positivo
![Screen Shot 2024-07-14 at 21 51 06](https://github.com/user-attachments/assets/a5531420-7b27-495a-829d-6705f40400af)

numero = int(input("Ingrese un número entero positivo: "))

if numero <= 0:

print("El número ingresado no es válido. Debe ser un entero positivo.")

else:

impares = []

for i in range(1, numero + 1, 2):

        impares.append(str(i))  # Convertir el número a cadena y agregarlo a la lista

print(", ".join(impares))








