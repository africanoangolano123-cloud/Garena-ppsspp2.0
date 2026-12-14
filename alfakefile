# ============================================================
#  ARENA PSP - Makefile (Fase 4B: cenario 3D + rede ad-hoc)
#  Usado pelo GitHub Actions com o kit pspdev. Gera o EBOOT.PBP
# ============================================================

TARGET = ArenaPSP
OBJS   = main.o

# Compilacao: otimizada (-O2), avisos ligados, C moderno
CFLAGS   = -O2 -G0 -Wall -std=gnu99 -fno-math-errno
CXXFLAGS = $(CFLAGS) -fno-exceptions -fno-rtti
ASFLAGS  = $(CFLAGS)

# Bibliotecas:
#   pspgum / pspgu          -> graficos 3D e 2D
#   pspnet_adhoc*, pspnet   -> ligacao ad-hoc entre duas PSPs
#   pspwlan, psputility     -> Wi-Fi e carregamento dos modulos de rede
#   m                       -> matematica (sin, cos, sqrt...)
LIBS = -lpspgum -lpspgu \
       -lpspnet_adhocmatching -lpspnet_adhocctl -lpspnet_adhoc -lpspnet \
       -lpspwlan -lpsputility -lm

# Informacao do jogo
EXTRA_TARGETS   = EBOOT.PBP
PSP_EBOOT_TITLE = Arena PSP

PSPSDK = $(shell psp-config --pspsdk-path)
include $(PSPSDK)/lib/build.mak
