#include <iostream>
#include <string>

using namespace std;

int main() {
    int speedMPH = 60;
    int distanceMiles = 60;
    string name = "Able";
    string car = "Audi";

    cout << "When " << name << " drives his " << car << " " 
         << distanceMiles << " miles, it takes " 
         << distanceMiles / speedMPH << " hour." << endl;

    return 0;
}
