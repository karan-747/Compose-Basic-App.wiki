Welcome to the Compose-Basic-App wiki!



\usepackage{enumitem}
\usepackage{multicol}
\newlist{multiitem}{itemize}{1}
\setlist[multiitem]{
    label=$\vcenter{\hbox{\tiny$\bullet$}}$,
    before=\begin{multicols}{1},
    after=\end{multicols}
}


        \begin{multiitem}[leftmargin=0.2cm]
         \item \textbf{Programming:} % Category
        {C/C++, Kotlin, Java, Python*}
        
        \item \textbf{Android:} 
        {Jetpack Compose, Coroutines, Room Library, Background Service, Dagger Hilt, MVVM*}
        
        \item \textbf{Electronics:} 
        {LTSpice, Verilog*}

        \item \textbf{Database Management:} % Category
        {MySQL, Firestore*}
        
        \item \textbf{CS Fundamentals:} 
        {OOPS, Computer Networks, Operating Systems*}
        
        \item \textbf{Miscellaneous:}
        {Git, Google Benchmark Library, Bazel*}
    \end{multiitem}