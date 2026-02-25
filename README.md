#include<stdio.h>
#include<string.h>
int main(){
	char str[100];
	int palindrome=1;
	printf("enter the string");
	fgets(str,100,stdin);
	int a=strlen(str);
	if(str[a-1]=='\n'){
		str[a-1]='\0';
		a--;
	}
        for(int i=0;i<a/2;i++){
		if(str[i]!=str[a-1-i]){
			palindrome=0;
		}
	}
	if(palindrome==1)
		printf("the string is palindrome");
	else
		printf("the string is not palindrome");
	return 0;
}
