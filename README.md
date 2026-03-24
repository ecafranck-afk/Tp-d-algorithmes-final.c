#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>

#define MAX_SALLES 5
#define MAX_APPAREILS 50

typedef struct {
    int id;
    char nom[50];
    char ip[20];
    char type[20];   // PC, serveur, routeur
    int statut;      // 1 = connecté, 0 = déconnecté
    int trafic;      // en Mo
} Appareil;

typedef struct {
    int idSalle;
    char nomSalle[50];
    Appareil appareils[MAX_APPAREILS];
    int nbAppareils;
    int traficTotal;
} Salle;

Salle reseau[MAX_SALLES];

// ------------------ Fonctions ------------------

void initialiserReseau() {
    for (int i = 0; i < MAX_SALLES; i++) {
        reseau[i].idSalle = i + 1;
        sprintf(reseau[i].nomSalle, "Salle %d", i + 1);
        reseau[i].nbAppareils = 0;
        reseau[i].traficTotal = 0;
    }
}

void ajouterAppareil() {
    int salleChoisie;
    printf("Choisir une salle (1-5): ");
    scanf("%d", &salleChoisie);

    if (salleChoisie < 1 || salleChoisie > MAX_SALLES) {
        printf("Salle invalide.\n");
        return;
    }

    Salle *salle = &reseau[salleChoisie - 1];

    if (salle->nbAppareils >= MAX_APPAREILS) {
        printf("Salle pleine.\n");
        return;
    }

    Appareil a;

    printf("ID: "); scanf("%d", &a.id);
    printf("Nom: "); scanf("%s", a.nom);
