# Dockerfile para Cassandra
FROM cassandra:latest

# (Opcional) Copiar configuraciones personalizadas si las tuvieras
# COPY cassandra.yaml /etc/cassandra/cassandra.yaml

# Exponer el puerto estándar (informativo)
EXPOSE 9042

# Comando de arranque (Docker ya sabe cuál es, pero puedes ser explícito)
CMD ["cassandra", "-f"]