# Objective: Understand how parameters affect output diversity.

# Use the same prompt with temperature = 0.2 and then with temperature = 0.9.

    “explain temperature in coding to a rookie”

        Temperature = 0.2 (Low)
            
            Output

                Temperature in coding controls how random or creative an AI model’s response will be.
                A low temperature makes the output more focused and consistent.
                A high temperature makes the output more varied and creative.
                It does not change the facts, only how the answer is written.

            I noticed the explanation is direct, structured, and predictable with no extra creativity.

        Temperature = 0.9 (High)

            Output (0.9)

                Think of temperature like a creativity dial for AI.
                When it’s low, the AI plays it safe and sticks to common, reliable answers.
                When it’s high, it starts experimenting — using different words, new examples, and sometimes surprising explanations.
                It’s like choosing between a calculator and a brainstorming partner.

            I observed that the explanation is more expressive and creative while still explaining the same idea.


# Repeat with different top-p values (e.g., 0.5 vs 1).

    Top-p = 0.5 (Lower)

        Lower top-p = the model only chooses from the most likely words.
        It limits vocabulary variety.


    Output (top-p = 0.5)

        Temperature in coding controls how random an AI model’s response will be.
        A low temperature produces consistent and focused answers.
        A high temperature produces more varied answers.
        It affects creativity but not correctness.

    The explanation feels safe and controlled, with simple and common wording.


    Top-p = 1 (Higher)
    The explanation uses broader vocabulary and feels slightly more flexible while still staying accurate.

        Top-p = 1 means the model can consider all possible words.
        This allows maximum vocabulary variety.

    Output (top-p = 1)

        Temperature in coding is like a creativity setting for AI systems.
        When the temperature is low, responses are steady, predictable, and focused.
        When it’s high, the AI explores more wording options and may sound more imaginative or expressive.
        It changes how the answer sounds, not the core meaning.


    
    Difference

        Temperature controls randomness directly.
        Top-p controls how many word options are allowed during selection.

        Low top-p = narrow word choices.
        High top-p = wider word choices.



# Record how the style, randomness, and focus of responses change.

    Temperature = 0.2
        
        The response is structured and formal, with very low randomness and strong focus on clear, predictable wording.

    Temperature = 0.9
        
        The response becomes more expressive and creative, with higher randomness and slightly looser focus.

    Top-p = 0.5
        
        The response feels controlled and safe, with limited randomness and tight focus due to restricted word choices.

    Top-p = 1
        
        The response shows broader vocabulary and more flexibility, with increased randomness while still maintaining overall coherence.


# Reflection

    Lower temperature and top-p values produce clearer, more focused, and predictable outputs, while higher values increase creativity, vocabulary variety, and randomness but may slightly reduce structural tightness.


    