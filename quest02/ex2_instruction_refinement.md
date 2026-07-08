# Objective: Convert vague requests into precise prompts.

    Start with a vague request like: “Tell me about AI.”

        "Tell me about temperature"

    Refine it step by step into a clear instruction

        “explain temperature in coding to a rookie”
        “Summarize the factors that determine temperature in coding in 5 bullet points”

        

## Compare outputs and note differences.

    "Tell me about temperature"

        Output:

            Temperature is a measure of how hot or cold something is. It reflects the average kinetic energy of particles in a substance. It is measured in units like Celsius, Fahrenheit, and Kelvin. Temperature affects weather, physical states of matter, and biological processes.
        
        This was to broad, had no contaxt and no target audience. Talked about body temperature as the model had to guess what I want.

    “explain temperature in coding to a rookie”

        Output:

            In coding, temperature usually refers to a setting in AI models that controls randomness. A low temperature (like 0.2) makes the output more predictable and focused. A high temperature (like 0.9) makes the output more creative and varied. For beginners, you can think of it as a “creativity dial.”

        This includes a specified context (coding), ta targetted audience, simpler tone and correct domain interpretation, which helps the model know that it isn't physics or chemistry thereby avoidng heavy jargons.


        “Summarize the factors that determine temperature in coding in 5 bullet points"

        Output:

            - Model architecture influences how randomness behaves.
            - The temperature parameter value directly controls randomness level.
            - Sampling methods (e.g., top-k, top-p) interact with temperature.
            - Training data affects how confident the model is in predictions.
            - Prompt clarity can affect how temperature impacts output variability.

        This specifies the output format,quantity of output, narrows scope and is more technically focused.
        The response becomes structured, analytical, more advanced, less beginner-friendly


## Reflection

    Key Differences Observed
        
        1. Domain Control

            The first prompt allowed multiple interpretations.
            The second fixed the domain (coding).

        2. Audience Control

            Adding “rookie” simplified vocabulary and examples.

        3. Format Control

            Adding “5 bullet points” forced structure.

        4. Depth Control

            The third prompt encourages technical reasoning instead of basic explanation.