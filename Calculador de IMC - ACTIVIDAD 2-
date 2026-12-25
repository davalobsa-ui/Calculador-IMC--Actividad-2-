usuario = (input("Escribe tu nombre: "))
print(usuario + " a continuación conocerás tu IMC, por favor sigue las siguientes instrucciones")
peso = (float(input("Escribe tu peso: ")))
print(f"Peso: {peso:.1f} kg")

print(usuario + " por favor escribe tu altura usando un punto. Por ejemplo: 1.80")
altura = (float(input("Escribe tu altura: ")))
print(f"altura: {altura:.2f} mts")

IMC = (peso/(altura**2))
print(usuario + " tu IMC es:" + str(IMC))

if IMC <= 18.5:
    print(usuario + " ten cuidado, tienes bajo peso")
elif IMC >=18.6 or IMC < 25:
    print(usuario + " felicidades, tienes normal")
elif IMC >= 25.1 and IMC < 30:
    print(usuario + " cuidado, tienes sobrepeso")
else:
    print(usuario + " cuidado, tienes obesidad")

print("Sigue las recomendaciones de tu médico, según tu resultado")