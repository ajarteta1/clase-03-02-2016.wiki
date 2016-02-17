/*
 * To change this template, choose Tools | Templates
 * and open the template in the editor.
 */
package aurora;

/**
 *
 * @author ajarteta
 */
public class Aurora {

    /**
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        // TODO code application logic here
       
    }
}
package aurora;

public class Profesores{
    
    private int cod;
    private String nom;
    private String cargo;
    private int salario;

    public Profesores(int cod, String nom, String cargo, int salario) {
        this.cod = cod;
        this.nom = nom;
        this.cargo = cargo;
        this.salario = salario;
    }

    public String getCargo() {
        return cargo;
    }

    public void setCargo(String cargo) {
        this.cargo = cargo;
    }

    public int getCod() {
        return cod;
    }

    public void setCod(int cod) {
        this.cod = cod;
    }

    public String getNom() {
        return nom;
    }

    public void setNom(String nom) {
        this.nom = nom;
    }

    public int getSalario() {
        return salario;
    }

    public void setSalario(int salario) {
        this.salario = salario;
    }
    
    
    
}
package aurora;
public class Estudiantes{
    
    private int cod;
    private String nom;
    public int prom;
    public String usuario;
    public String contraseña;

    public Estudiantes(int cod, String nom) {
        this.cod = cod;
        this.nom = nom;
    }

    public Estudiantes(String usuario, String contraseña) {
        this.usuario = usuario;
        this.contraseña = contraseña;
    }

    public int getCod() {
        return cod;
    }

    public void setCod(int cod) {
        this.cod = cod;
    }

    public String getNom() {
        return nom;
    }

    public void setNom(String nom) {
        this.nom = nom;
    }
    
            
    
}
package aurora;

public class Cursos {

    public static void main(String[] args) {
        Estudiantes[] estudiante = new Estudiantes[10];
        for (int i = 0; i < 10; i++) {
            Estudiantes[i];
        }
    }
}
package aurora;

public class Semestre{

}
package aurora;
public class Notas{    
    
    private Estudiantes estudiante;
    private Cursos curso;
    private float valor;

    public Notas(Estudiantes estudiante, Cursos curso, float valor) {
        this.estudiante = estudiante;
        this.curso = curso;
        this.valor = valor;
    }

    public Estudiantes getEstudiante() {
        return estudiante;
    }

    public void setEstudiante(Estudiantes estudiante) {
        this.estudiante = estudiante;
    }

    public Cursos getCurso() {
        return curso;
    }

    public void setCurso(Cursos curso) {
        this.curso = curso;
    }

    public float getValor() {
        return valor;
    }

    public void setValor(float valor) {
        this.valor = valor;
    }
    
    
    
    
}


