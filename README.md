# prueba
mi primer repertorio
"""
Convierte coordenadas UTM de un CSV de campo a latitud y longitud (WGS 84).

Uso:
    python convertidor_utm.py entrada.csv salida.csv --zona 13 --este este --norte norte
"""

import argparse
from functools import lru_cache

import pandas as pd
from pyproj import Transformer

ZONAS_MEXICO = range(11, 17)  # zonas UTM norte que cubren México: 11N a 16N


@lru_cache(maxsize=None)
def transformador(zona: int) -> Transformer:
    """WGS 84 / UTM zona N (EPSG:326NN) a latitud y longitud (EPSG:4326)."""
    return Transformer.from_crs(f"EPSG:{32600 + zona}", "EPSG:4326", always_xy=True)


def utm_a_latlon(este: float, norte: float, zona: int) -> tuple[float, float]:
    """Devuelve (latitud, longitud) en grados decimales. Lanza ValueError si los datos no son válidos."""
    if zona not in ZONAS_MEXICO:
        raise ValueError(f"zona {zona} fuera de México (11N-16N)")
    if not 100_000 <= este <= 900_000:
        raise ValueError(f"este {este} fuera del rango UTM")
    if not 0 <= norte <= 10_000_000:
        raise ValueError(f"norte {norte} fuera del rango UTM")
    lon, lat = transformador(zona).transform(este, norte)
    return lat, lon


def convertir_csv(entrada: str, salida: str, zona: int, col_este: str, col_norte: str) -> None:
    df = pd.read_csv(entrada)
    latitudes, longitudes, errores = [], [], []

    # El número de fila coincide con Excel: la fila 1 es el encabezado
    for fila, (este, norte) in enumerate(zip(df[col_este], df[col_norte]), start=2):
        try:
            lat, lon = utm_a_latlon(float(este), float(norte), zona)
            latitudes.append(round(lat, 6))
            longitudes.append(round(lon, 6))
            errores.append("")
        except (ValueError, TypeError) as e:
            latitudes.append(None)
            longitudes.append(None)
            errores.append(f"fila {fila}: {e}")

    df["latitud"] = latitudes
    df["longitud"] = longitudes
    df["error"] = errores
    df.to_csv(salida, index=False)

    n_errores = sum(1 for e in errores if e)
    print(f"Listo: {len(df) - n_errores} filas convertidas, {n_errores} con error. Salida: {salida}")
    for e in errores:
        if e:
            print(" ", e)


def main() -> None:
    p = argparse.ArgumentParser(description="Convierte coordenadas UTM a lat/lon")
    p.add_argument("entrada")
    p.add_argument("salida")
    p.add_argument("--zona", type=int, default=13, help="zona UTM norte (13 cubre la mayor parte de Durango)")
    p.add_argument("--este", default="este", help="nombre de la columna de este")
    p.add_argument("--norte", default="norte", help="nombre de la columna de norte")
    a = p.parse_args()
    convertir_csv(a.entrada, a.salida, a.zona, a.este, a.norte)


if __name__ == "__main__":
    main()
