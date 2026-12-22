# sistema_de_chamados_incompleto
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
    typedef enum {
        Nivel_1,
        Nivel_2,
        Nivel_3,
        Nivel_4;
        
    }tipo_chamado;
    
    typedef enum {
        RESOLVIDO,
        NAO_RESOLVIDO,
        PENDENTE,
    }status_chamado;
    
    typedef struct {
        char name_cargo[255];
    }dados_solicitante;
    
    void
