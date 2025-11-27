# CProgram_login
//It's a C program for login purpose. This program mainly focuses on checking whether the password is correct or not with some conditions.
#include<stdio.h>
#include<string.h>
int passwordcheck(char*);
int main(){
        char name[50],mailid[50],username[50],password[50],confirmpass[50],*pass;
        printf("enter name: ");
        scanf("%s",name);
        printf("\n");
        printf("enter mailid: ");
        scanf("%s",mailid);
        printf("\n");
        scanf("%s",username);
        printf("\n");
        printf("enter password: ");
        scanf(" %s",password);
        printf("\n");
        printf("enter confirm password: ");
        scanf("%s",confirmpass);
        printf("\n");
        pass=&confirmpass;
        int q,p,f=0;
        for(int k=1;;k++){
                p=strcmp(password,confirmpass);
                if(p==0)
                        q=passwordcheck(pass);
                if(q==1){
                        break;
                }
                else{
                        printf("reenter password: ");
                        scanf("%s",password);
                        scanf(" %s",confirmpass);
                }
        }
        if(q==1)
                printf("PASSWORD CONFIRMED\n");
        char login_name[50],login_password[50];
        printf("enter login name: ");
        scanf("%s",login_name);
        printf("enter login password: ");
        scanf("%s",login_password);
        int a=strcmp(username,login_name);
        int b=strcmp(confirmpass,login_password);
        if(a==0 && b==0)
                printf("LOGIN SUCCEED\n");
        else
                printf("INCORRECT USERNAME OR PASSWORD\n");
}
int passwordcheck(char *p){
        int i,j,uc=0,lc=0,nc=0,flag=0;
        for(i=0;p[i];i++){
                if(p[i]>='a' && p[i]<='z')
                        lc++;
                if(p[i]>='A' && p[i]<='Z')
                        uc++;
                if(p[i]>='0' && p[i]<='9')
                        nc++;
        }
        if(uc>=1 && lc>=1 && uc+lc>=6 && nc>=1){
                for(j=0;p[j];j++){
                        if((p[j]>=33 && p[j]<=47) || (p[j]>=58 && p[j]<=64) || (p[j]>=123 && p[j]<=126))
                                flag=1;
                }
        }
        return flag;
}
